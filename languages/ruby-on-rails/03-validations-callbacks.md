# Validations & Callbacks

> ← Back to [Ruby on Rails cheat sheet](../ruby-on-rails.md)

## TL;DR

- `save` runs: `before_validation` → validations → `after_validation` → `before_save` → `before_create` → INSERT/UPDATE → `after_create` → `after_save`.
- The DB transaction wraps `before_save` through `after_save`; `after_commit` runs **outside** it.
- `valid?` stops after `after_validation` and never reaches the database.
- Raising or `throw(:abort)` in `before_*` rolls the save back.

**Contents**

- [ACTIVERECORD VALIDATIONS & CALLBACKS](#activerecord-validations--callbacks)
- [1. Where the Database Transaction Actually Starts (Crucial)](#1-where-the-database-transaction-actually-starts-crucial)
- [2. The `valid?` Branch](#2-the-valid-branch)
- [Summary of the Lifecycle](#summary-of-the-lifecycle)

---

## ACTIVERECORD VALIDATIONS & CALLBACKS

*(The original Notion lifecycle diagram was not exportable; see the text diagram under "Summary of the Lifecycle" below.)*

## 1. Where the Database Transaction Actually Starts (Crucial)

In your diagram, the transaction is shown starting at `Database INSERT / UPDATE`.

In ActiveRecord, the **database transaction opens before `before_save`**:

- **Inside the Transaction:** `before_save` $\rightarrow$ `before_create` $\rightarrow$ `INSERT/UPDATE` $\rightarrow$ `after_create` $\rightarrow$ `after_save`.
- **Outside the Transaction:** `after_commit` / `after_create_commit`.

Because `before_save` and `before_create` execute *inside* the open transaction, raising an exception or returning `throw(:abort)` in those callbacks triggers a SQL `ROLLBACK` of the transaction. Similarly, if an exception occurs in `after_save` or `after_create`, the database write is also rolled back.

## 2. The `valid?` Branch

The box `event.save / valid?` suggests both methods follow the entire downward chain.

- **`event.save`** continues all the way down to database commit and `after_commit`.
- **`event.valid?`** stops immediately after **`after_validation`**. It never triggers `before_save` or any database operations.

## Summary of the Lifecycle

```txt
Event.new
  └── after_initialize

event.valid? (stops here) ──┐
                            ▼
                    before_validation
                            ▼
                     Run Validations
                            ▼
                    after_validation
                            │
event.save (continues) ─────┘
  │
  ├── [BEGIN DATABASE TRANSACTION]
  │     ├── before_save
  │     ├── before_create (or before_update)
  │     ├── SQL INSERT / UPDATE
  │     ├── after_create (or after_update)
  │     └── after_save
  └── [COMMIT TRANSACTION]
        └── after_commit / after_create_commit
```

```rb

# ==========================================
# 5. VALIDATIONS & CALLBACKS (Enterprise Patterns)
# ==========================================

class User < ApplicationRecord
  # ------------------------------------------
  # 1. BUILT-IN VALIDATIONS
  # ------------------------------------------
  # presence, uniqueness (often combined with case insensitivity and scope)
  validates :email, presence: true, uniqueness: { case_sensitive: false }

  # Scoped uniqueness (e.g., user can only have one active subscription of a certain type)
  validates :plan_id, uniqueness: { scope: :status, message: "already active" }

  # Format via Regex
  validates :username, format: { with: /\A[a-zA-Z0-9]+\Z/ }

  # ------------------------------------------
  # 2. CUSTOM VALIDATIONS
  # ------------------------------------------
  # Use `validate` (singular) for custom methods
  validate :expiration_date_cannot_be_in_the_past
  
  # Using an inline lambda (preferred for short checks)
	validates :tax_id, presence: true, if: -> { country == 'US' }
	
	# Using a symbol method name
	validates :card_number, presence: true, if: :paying_with_card?
	
	# Run only when creating a new record
	validates :terms_accepted, acceptance: true, on: :create

	# Run only during a custom wizard context (triggered via @user.save(context:    :wizard_step_two))
	validates :shipping_address, presence: true, on: :wizard_step_two

  def expiration_date_cannot_be_in_the_past
    if expires_at.present? && expires_at < Date.today
      errors.add(:expires_at, "can't be in the past")
    end
  end

  # Enterprise Pattern: Extract complex validations into their own classes to keep models skinny
	validates_with EmailValidator
  class EmailValidator < ActiveModel::Validator
    def validate(record)
      unless record.email.match?(URI::MailTo::EMAIL_REGEXP)
        record.errors.add(:email, "is not a valid email format")
      end
    end
  end

  # ------------------------------------------
  # 3. CALLBACKS (Lifecycle Hooks)
  # ------------------------------------------
  # Runs BEFORE validations
  before_validation :normalize_email

  # Runs BEFORE saving to DB (both create and update)
  before_save :encrypt_password, if: :password_changed?
  
  

  # IMPORTANT INTERVIEW GOTCHA: `after_save` vs `after_commit`
  # Bad: `after_save` fires BEFORE the DB transaction finishes.
  # If a background job is enqueued here, the job might try to find the record
  # before it actually exists in the database!
  after_save :send_welcome_email # DANGEROUS FOR BACKGROUND JOBS

  # Good: Fires ONLY after the DB transaction is fully written and unlocked.
  after_commit :enqueue_welcome_job, on: :create

  # ------------------------------------------
  # 4. SKIPPING VALIDATIONS & CALLBACKS
  # ------------------------------------------
  # Sometimes you need to forcefully update DB without triggering the lifecycle.

  # update_column(s): Directly executes raw SQL UPDATE.
  # Skips ALL validations, callbacks, and does NOT update `updated_at`.
  # Extremely fast, but use with caution.
  def forcefully_deactivate!
    update_columns(status: 'inactive', deactivated_at: Time.current)
  end

  # update_all: Updates multiple records directly in SQL. Skips everything.
  # User.where(active: false).update_all(deleted: true)

  private

  def normalize_email
    self.email = email.downcase.strip if email.present?
  end

  def enqueue_welcome_job
    WelcomeEmailJob.perform_later(self.id)
  end
end

class Document < ApplicationRecord
  after_create :upload_to_s3
  after_rollback :delete_from_s3_if_failed # Fires ONLY if the DB transaction aborts!

  private

  def upload_to_s3
    S3Client.upload(file) # If something blows up later in the transaction...
  end

  def delete_from_s3_if_failed
    S3Client.delete(file) # ...this cleans up the orphaned cloud asset!
  end
end

class Post < ApplicationRecord
  belongs_to :user, touch: true # Automatically updates user.updated_at when a post changes!
end
```

1. **`will_save_change_to_attribute?` (Before Save / In-Flight):**
   - Use this in `before_validation`, `before_save`, and `before_create` / `before_update`.
   - It checks whether a change is queued in memory to be written to the database.
   - Associated inspection helper: `attribute_change_to_be_saved` (returns `[old_val, new_val]`).
2. **`saved_change_to_attribute?` (After Save / Committed):**
   - Use this in `after_save`, `after_update`, `after_commit`, and `after_update_commit`.
   - It checks whether a change was just committed to the database.
   - Associated inspection helper: `saved_change_to_attribute` (returns `[old_val, new_val]`).
3. **`attribute_changed?` (Outside Callbacks):**
   - Retained primarily for checking unsaved mutations outside of callback chains (e.g., in service objects or console checks before calling `.save`).

## Related

- [SQL: constraints in the database](../../databases/sql-examples/01-schema-ddl.md)
