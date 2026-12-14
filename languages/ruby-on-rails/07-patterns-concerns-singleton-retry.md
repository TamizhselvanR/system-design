# Patterns: Concerns, Singleton & Retries

> ← Back to [Ruby on Rails cheat sheet](../ruby-on-rails.md)

## TL;DR

- **Concerns** (`ActiveSupport::Concern`) share behaviour across models/controllers and support `scope`, `validates` and callbacks, which plain modules can't; don't turn everything into a concern.
- **Singleton**: `include Singleton` (private `new`, `.instance`) or build it by hand; unsafe if it holds mutable state under multi-threaded Puma.
- **Retries with exponential backoff**: the `retriable` gem, plain Ruby, or ActiveJob's retry in a background worker.

**Contents**

- [🧩 What are Concerns in Ruby on Rails?](#-what-are-concerns-in-ruby-on-rails)
- [👑 Singleton Pattern in Ruby](#-singleton-pattern-in-ruby)
- [Retrying with Exponential Backoff](#retrying-with-exponential-backoff)

---

## 🧩 What are Concerns in Ruby on Rails?

**Concerns** (built using `ActiveSupport::Concern`) are a design pattern in Rails used to extract shared behavior out of bloated models or controllers into modular, reusable components.

They help you adhere to the **Single Responsibility Principle (SRP)** and keep your codebase clean without resorting to deeply nested class inheritance.

### 🛑 The Problem Concerns Solve (Standard Ruby Modules vs. Rails)

In standard Ruby, if you want to share methods across multiple classes, you use a module with `include`:

```txt
module Greeter
  def say_hello; puts "Hello!"; end
end

class User
  include Greeter
end
```

**The Catch:** Standard Ruby modules **cannot** easily handle Rails-specific class methods (like `scope`, `has_many`, or `validates`) or lifecycle callbacks (like `before_save`) when mixed into a model. If you try to write `validates :email, presence: true` directly inside a regular Ruby module, it breaks or runs in the wrong context.

**`ActiveSupport::Concern` fixes this.** It acts as a wrapper that automatically hooks validations, callbacks, associations, and class methods into the host class when included.

### 📝 Example: A Reusable Model Concern

Imagine you have multiple models (`Post`, `Video`, `Course`) that all need publishing functionality (status management, timestamps, and scopes). Instead of duplicating code, you extract it into a concern.

#### 1. Create the Concern (`app/models/concerns/publishable.rb`)

```txt
module Publishable
  extend ActiveSupport::Concern

  # Everything inside `included do` runs in the context of the host model
  # (e.g., Post or Video) when the module is included.
  included do
    validates :status, presence: true

    # Scopes
    scope :published, -> { where(status: 'published') }
    scope :drafts, -> { where(status: 'draft') }
  end

  # Instance methods available to any object that includes this concern
  def publish!
    update(status: 'published', published_at: Time.current)
  end

  def published?
    status == 'published'
  end

  # Class-level methods (alternative to `self.included`)
  class_methods do
    def total_published
      published.count
    end
  end
end
```

#### 2. Include it in Your Model (`app/models/post.rb`)

```txt
class Post < ApplicationRecord
  include Publishable # Instantly gains all validations, scopes, and methods!

  # Post-specific logic can stay right here
  belongs_to :user
end
```

### 🎮 Controller Concerns Too!

Concerns aren't just for models; they are heavily used in controllers to share request-handling logic.

Looking back at your Section 1 cheat sheet, you saw this line:

```txt
class Api::V1::OrdersController < ApplicationController
  include Pagination # Extracts shared logic (e.g., page/per_page) into a module
```

A controller concern looks very similar and allows multiple controllers to share things like pagination helpers, custom header injections, or error handling blocks seamlessly.

### ⚠️ When *Not* to Use Concerns (The Anti-Pattern Warning)

A common mistake junior-to-mid Rails developers make is turning *every* chunk of code into a concern just to make a model file shorter.

- **Don't use concerns as a junk drawer** for complex business logic.
- If a concern starts managing heavy business logic with state transitions, multi-table transactions, or complex orchestration, it should usually be refactored into a **Service Object** instead! Use concerns strictly for shared behavior, scopes, and data formatting traits.

## 👑 Singleton Pattern in Ruby

The **Singleton pattern** ensures that a class has only **one instance** throughout the entire application lifecycle and provides a global point of access to it. It’s commonly used for configuration managers, loggers, or database connection pools.

Ruby makes implementing the Singleton pattern remarkably easy because it comes with a built-in standard library module: `require 'singleton'`.

### 1. The Idiomatic Ruby Way (Using the `Singleton` Module)

When you include the `Singleton` module, Ruby automatically makes the `.new` method private and provides a class method `.instance` that guarantees only one object is ever created.

```txt
require 'singleton'

class ConfigurationManager
  include Singleton

  attr_accessor :environment

  def initialize
    # This block runs ONLY ONCE when the single instance is first created.
    @environment = "development"
    puts "ConfigurationManager initialized!"
  end
end

# ==========================================
# USAGE & PROOF
# ==========================================

# ❌ BLOCKED: You cannot call `.new` directly anymore
begin
  ConfigurationManager.new
rescue NoMethodError => e
  puts "Blocked: #{e.message}" # private method `new' called for ConfigurationManager:Class
end

# ✅ ALLOWED: Fetch the single global instance using `.instance`
config1 = ConfigurationManager.instance
config1.environment = "production"

config2 = ConfigurationManager.instance
puts config2.environment # Output: "production"

# Proof that both variables point to the *exact same object in memory*
p config1.object_id == config2.object_id # Output: true
```

### 2. How to Write a Singleton Manually (Interview Concept)

If an interviewer asks you how the Singleton pattern works under the hood without using Ruby's built-in module, you implement it by:

1. Making `initialize` private.
2. Storing the instance in a class instance variable.
3. Providing a class method to check if it exists before creating it.
   <p>
   </p>

```rb
class ManualSingleton
  @instance = nil # Class instance variable to hold the single object

  class << self
    def instance
      # Lazy initialization: create it only if it doesn't exist yet
      @instance ||= new
    end
  end

  private_class_method :new # Blocks external calls to .new

  def initialize
    @created_at = Time.current
  end
end

# Usage:
s1 = ManualSingleton.instance
s2 = ManualSingleton.instance
p s1 == s2 # Output: true
```

### ⚠️ A Word of Caution in Rails

While Singletons are great for stateless utilities or config containers, be careful when using them in multi-threaded web servers like Puma (which we discussed earlier). If your Singleton object stores **mutable state** (like user data or request-specific info), different worker threads will overwrite each other's data, causing severe race conditions and bugs!

## Retrying with Exponential Backoff

In Ruby and Rails, you have a few ways to achieve this depending on whether you want a clean gem-based DSL (the direct equivalent to Python's `tenacity`), a native Ruby implementation, or a built-in Rails background job handler.

#### Option 1: Using the `retriable` Gem (Closest to `tenacity`)

Ruby uses the **`retriable`** gem, which wraps code blocks with exponential backoff, matching Python's behavior cleanly.

**1. Add to your `Gemfile`:**

```txt
gem 'retriable'
```

**2. Implementation:**

```txt
require 'retriable'
require 'net/http'
require 'json'

class TransientAPIError < StandardError; end

def call_external_service(url)
  # Retriable handles attempts, exponential backoff, and exception filtering out-of-the-box
  Retriable.retriable(
    tries: 3,
    base_interval: 2,   # Initial wait time (2 seconds)
    max_interval: 10,   # Maximum interval cap
    multiplier: 2.0,    # Exponential multiplier (2s, 4s, 8s...)
    on: TransientAPIError
  ) do
    uri = URI(url)
    response = Net::HTTP.get_response(uri)

    if response.code.to_i >= 500
      raise TransientAPIError, "Server error, retrying..."
    end

    JSON.parse(response.body)
  end
end
```

#### Option 2: Native Ruby (Zero Gems)

If you don't want to install any external dependencies, you can implement the exponential backoff loop using a standard `begin...rescue...retry` structure:

```txt
require 'net/http'
require 'json'

class TransientAPIError < StandardError; end

def call_external_service(url)
  attempts = 0
  max_attempts = 3

  begin
    uri = URI(url)
    response = Net::HTTP.get_response(uri)

    if response.code.to_i >= 500
      raise TransientAPIError, "Server error, retrying..."
    end

    JSON.parse(response.body)
  rescue TransientAPIError => e
    attempts += 1

    if attempts < max_attempts
      # Calculate exponential wait: 2^1 = 2s, 2^2 = 4s, capped at max 10s
      sleep_time = [2 ** attempts, 10].min
      sleep(sleep_time)
      retry
    else
      raise e # Reraise when attempts run out (equivalent to reraise=True)
    end
  end
end
```

#### Option 3: Rails ActiveJob (If running in a Background Worker)

If this code is being executed inside an asynchronous background worker (like Sidekiq via **ActiveJob**), you don't need a gem or custom loop. Rails handles retries natively using `retry_on`:

```txt
class ExternalApiJob < ApplicationJob
  queue_as :default

  # Automatically catches TransientAPIError, retries up to 3 times
  # using an exponential backoff algorithm.
  retry_on TransientAPIError, attempts: 3, wait: :exponential

  def perform(url)
    uri = URI(url)
    response = Net::HTTP.get_response(uri)

    if response.code.to_i >= 500
      raise TransientAPIError, "Server error, retrying..."
    end

    # Handle successful response data...
  end
end
```

## Related

- [Resilience: retries, backoff & circuit breakers](../../fundamentals/resilience-patterns.md)
