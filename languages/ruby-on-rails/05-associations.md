# Associations

> ← Back to [Ruby on Rails cheat sheet](../ruby-on-rails.md)

## TL;DR

- Prefer `has_many :through` over HABTM (you will need join-table metadata).
- **Polymorphic** associations use `*_type` + `*_id` columns; **STI** stores subclasses in one table with a `type` column.
- `inverse_of` avoids extra queries; `belongs_to` is required by default since Rails 5.
- Double-polymorphic many-to-many (entities ↔ activities) uses a join model with `source_type`; combine with `accepts_nested_attributes_for` to link records in one request.

**Contents**

- [ASSOCIATIONS & ADVANCED RELATIONSHIPS](#associations--advanced-relationships)
- [7c. DOUBLE-POLYMORPHIC MANY-TO-MANY (Entities & Activities)](#7c-double-polymorphic-many-to-many-entities--activities)
- [8b. NESTED ATTRIBUTES (With Polymorphic Associations)](#8b-nested-attributes-with-polymorphic-associations)

---

## ASSOCIATIONS & ADVANCED RELATIONSHIPS

Understanding complex relationships (Polymorphism, STI, and memory optimization) is a staple of senior-level interviews.

```rb
# ==========================================
# 7. ADVANCED ASSOCIATIONS
# ==========================================

# ------------------------------------------
# 1. THE JOIN MODEL (Many-to-Many)
# ------------------------------------------
# In enterprise apps, NEVER use `has_and_belongs_to_many` (HABTM).
# Always use `has_many :through` because you inevitably need to add
# metadata (e.g., timestamps, roles) to the join table later.

class User < ApplicationRecord
  has_many :user_roles
  has_many :roles, through: :user_roles
end

class UserRole < ApplicationRecord
  # The Join Table (user_roles)
  belongs_to :user
  belongs_to :role
  # Now you can have attributes here like `granted_by_id` or `expires_at`
end

# ------------------------------------------
# 2. POLYMORPHIC ASSOCIATIONS
# ------------------------------------------
# A model can belong to more than one other model on a single association.
# Requires two columns on the polymorphic table: `commentable_type` (String) and `commentable_id` (Integer).

tablename: comments
class Comment < ApplicationRecord
  belongs_to :commentable, polymorphic: true
end

class Article < ApplicationRecord
  has_many :comments, as: :commentable
end

class Photo < ApplicationRecord
  has_many :comments, as: :commentable
end

# Usage:
# article.comments.create(body: "Great read!")
# Creates a comment with commentable_type: "Article", commentable_id: article.id

# ------------------------------------------
# 3. SINGLE TABLE INHERITANCE (STI)
# ------------------------------------------
# Storing multiple subclasses in a single database table.
# Requires a `type` string column in the database.

class Vehicle < ApplicationRecord
  # Shared logic here
  scope :active, -> { where(status: 'active') }
end

class Car < Vehicle
  # DB automatically sets `type: "Car"` when saving.
  def wheels; 4; end
end

class Motorcycle < Vehicle
  # DB automatically sets `type: "Motorcycle"`.
  def wheels; 2; end
end

# Usage:
# Vehicle.all -> Returns array of Car and Motorcycle objects
# Car.all -> Generates SQL: SELECT * FROM vehicles WHERE type = 'Car'

# ------------------------------------------
# 4. OPTIMIZING MEMORY (`inverse_of`)
# ------------------------------------------
# Tells Rails that two associations point to the same objects in memory,
# preventing unnecessary database queries and object instantiation.

class Author < ApplicationRecord
  # Without inverse_of, `book.author` might trigger a new query or instantiate
  # a separate Author object in memory.
  has_many :books, inverse_of: :author
end

class Book < ApplicationRecord
  belongs_to :author, inverse_of: :books
end

# ------------------------------------------
# 5. OPTIONAL BELONGS TO (Rails 5+)
# ------------------------------------------
class Order < ApplicationRecord
  # By default, `belongs_to` validates the presence of the associated record.
  # If a relationship can be null (e.g., a guest user's order), explicitly state it:
  belongs_to :user, optional: true
end
```

## 7c. DOUBLE-POLYMORPHIC MANY-TO-MANY (Entities & Activities)

### The `entity_associations` Database Table

If a single Email (ID: 55) is sent to both a Contact (ID: 10) and a Lead (ID: 42), the table looks like this:

| **id** | **entity_type** | **entity_id** | **activity_type** | **activity_id** |
| --- | --- | --- | --- | --- |
| 1 | **"Contact"** | **10** | **"Email"** | **55** |
| 2 | **"Lead"** | **42** | **"Email"** | **55** |
| 3 | **"Contact"** | **10** | **"SMS"** | **88** |

### 2. The Join Model

```rb
class EntityAssociation < ApplicationRecord
  belongs_to :entity, polymorphic: true
  belongs_to :activity, polymorphic: true
end
```

### 3. The "Activity" Models (Email, SMS)

*Enterprise trick: Use **`source_type`** to tell Rails exactly which model to look for through the polymorphic association.*

```rb
class Email < ApplicationRecord
  has_many :entity_associations, as: :activity

  # Fetches all Contacts associated with this email
  has_many :contacts,
           through: :entity_associations,
           source: :entity,
           source_type: 'Contact'

  # Fetches all Leads associated with this email
  has_many :leads,
           through: :entity_associations,
           source: :entity,
           source_type: 'Lead'
end

class SMS < ApplicationRecord
  has_many :entity_associations, as: :activity
  has_many :contacts, through: :entity_associations, source: :entity, source_type: 'Contact'
end
```

### 4. The "Entity" Models (Contact, Lead)

```rb
class Contact < ApplicationRecord
  has_many :entity_associations, as: :entity

  # Fetches all Emails sent to this specific contact
  has_many :emails,
           through: :entity_associations,
           source: :activity,
           source_type: 'Email'

  has_many :sms_messages,
           through: :entity_associations,
           source: :activity,
           source_type: 'SMS'
end

class Lead < ApplicationRecord
  has_many :entity_associations, as: :entity
  has_many :emails, through: :entity_associations, source: :activity, source_type: 'Email'
end
```

### 5. Usage Example

```rb
contact = Contact.find(1)
lead = Lead.find(2)

# Create a single email
blast_email = Email.create(subject: "New Feature Launch!")

# Link the single email to BOTH the Contact and the Lead
blast_email.contacts << contact
blast_email.leads << lead

# Querying
blast_email.contacts # => Returns [Contact(id: 1)]
blast_email.leads    # => Returns [Lead(id: 2)]

contact.emails       # => Returns [Email(id: 55)]
```

## 8b. NESTED ATTRIBUTES (With Polymorphic Associations)

Here is how you use `accepts_nested_attributes_for` with the `EntityAssociation` setup. This allows you to create an `Email` and link it to multiple `Contacts` or `Leads` in a single API call.

```rb
# ==========================================
# 8b. POLYMORPHIC NESTED ATTRIBUTES
# ==========================================

# ------------------------------------------
# 1. THE MODEL
# ------------------------------------------
class Email < ApplicationRecord
  has_many :entity_associations, as: :activity, dependent: :destroy

  # Allow the Email model to save records directly into the join table
  accepts_nested_attributes_for :entity_associations,
                                allow_destroy: true,
                                reject_if: :all_blank
  accepts_nested_attributes_for :entity_associations,
          allow_destroy: true,
          reject_if: ->(attrs) { attrs['entity_id'].blank? || attrs['entity_type'].blank? }
end

# ------------------------------------------
# 2. THE CONTROLLER
# ------------------------------------------
class EmailsController < ApplicationController
  def create
    @email = Email.new(email_params)

    if @email.save
      render json: @email, status: :created
    else
	    # In your controller error block:
			render json: { errors: @email.errors.full_messages }, status: :unprocessable_entity
# Output example: ["Entity associations entity must exist", "Subject can't be blank"]
    end
  end

  private

  def email_params
    params.require(:email).permit(
      :subject,
      :body,
      # INTERVIEW GOTCHA: Because the join table is polymorphic on the `entity` side,
      # you must explicitly permit `entity_type` and `entity_id`.
      entity_associations_attributes: [
        :id,            # Needed for updating existing joins
        :entity_type,   # e.g., "Contact" or "Lead"
        :entity_id,     # e.g., 10 or 42
        :_destroy       # Needed for deleting the link
      ]
    )
  end
end

# ------------------------------------------
# 3. THE FRONTEND PAYLOAD (JSON)
# ------------------------------------------
# When submitting the form or API request, the client specifies
# which Entities (Contacts/Leads) should receive this Email.
#
# {
#   "email": {
#     "subject": "Q3 Earnings Report",
#     "body": "Here is the report...",
#     "entity_associations_attributes": [
#       { "entity_type": "Contact", "entity_id": 10 }, # Links Email to Contact #10
#       { "entity_type": "Lead", "entity_id": 42 }     # Links Email to Lead #42
#     ]
#   }
# }
```
