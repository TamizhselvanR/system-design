# Control Flow, Lambdas & OOP

> ← Back to [Ruby cheat sheet](../ruby.md)

## TL;DR

- Control flow, lambdas and a worked OOP example in one snippet.
- The OOP ideas (encapsulation, inheritance, polymorphism, modules/mixins) are mapped line by line to the code.

**Contents**

- [Control Flow, Lambdas & OOP](#control-flow-lambdas--oop)
- [🧠 OOP Pillars Breakdown in this Snippet](#-oop-pillars-breakdown-in-this-snippet)

---

## Control Flow, Lambdas & OOP

```rb
# Case Statements (Example: RPN Calculator)
case t
when "+" then stack << a + b
when "-" then stack << a - b
when "*" then stack << a * b
when "/"
  # fdiv(b).to_i ensures truncation toward zero (required for negative numbers in )
  stack << a.fdiv(b).to_i
end

# Lambdas (Useful for recursive closures without passing memo hashes around)
get_copy = lambda do |node|
  return nil if node.nil?

  # If we haven't copied this node yet, create it
  copy_hash[node] ||= Node.new(node.val)
  copy_hash[node]
end
get_copy.call(current_node)

# Standard Class Structure for LeetCode/DSA
class Solution
  def check_valid_string(s)
    @s = s
    @memo = {}
    recurse(0, 0)
  end

  private

  def recurse(open, n)
    # Recursion logic here
  end
end
```

```rb
# 1. MODULE / MIXIN (Behavior sharing / Composition)
module Loggable
  def log_dispatch(type)
    puts "[AUDIT] Dispatched #{type} to #{@recipient}"
  end
end

# 2. BASE CLASS (Encapsulation)
class Notification
  include Loggable # Mixing in module behavior

  # Encapsulated state (read-only accessors)
  attr_reader :recipient, :message

  def initialize(recipient, message)
    @recipient = recipient
    @message = message
  end

  # Interface method intended to be overridden (Polymorphism)
  def deliver
    raise NotImplementedError, "Subclasses must implement the deliver method"
  end

  private # Encapsulation: internal helper method protected from the outside

  def formatted_content
    "PRIORITY: #{@message}"
  end
end

# 3. INHERITANCE & POLYMORPHISM (Subclass 1)
class EmailNotification < Notification
  def deliver
    content = formatted_content # Accessing private method from parent
    log_dispatch("Email")
    puts "Sending Email to <#{recipient}> with body: '#{content}'"
  end
end

# 4. INHERITANCE & POLYMORPHISM (Subclass 2)
class SmsNotification < Notification
  def deliver
    log_dispatch("SMS")
    puts "Sending SMS to phone (#{recipient}): '#{message}'"
  end
end

# ==========================================
# USAGE & EXECUTION
# ==========================================

# Instantiate different objects
email = EmailNotification.new("alice@example.com", "Your report is ready.")
sms = SmsNotification.new("+15550192", "Your OTP is 4829.")

# Polymorphism in action: Calling the same `.deliver` method
# on different objects executes their respective subclass behaviors.
[email, sms].each(&:deliver)
```

## 🧠 OOP Pillars Breakdown in this Snippet

1. **Encapsulation:** State (`@recipient`, `@message`) is protected inside the objects and only exposed selectively via `attr_reader`. Internal logic like `formatted_content` is hidden using `private`.
2. **Inheritance:** `EmailNotification` and `SmsNotification` inherit shared attributes and behavior from the `Notification` parent class.
3. **Polymorphism:** Both subclasses implement their own version of the `deliver` method, allowing them to be treated uniformly in a collection (`[email, sms].each(&:deliver)`).
4. **Modules / Mixins:** `Loggable` provides modular code reuse via `include`, which acts as Ruby's clean alternative to multiple inheritance.
