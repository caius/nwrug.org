# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

NWRUG.ORG is the website for the North West Ruby User Group, a Manchester-based Ruby user group. This is a Rails 8.0 application running on Ruby 3.4.8 with a MySQL database.

## Development Commands

### Initial Setup
```bash
bin/setup
```
Installs dependencies, prepares database, and starts the development server. Requires MySQL to be installed and running locally.

To skip automatic server start:
```bash
bin/setup --skip-server
```

### Running the Application
```bash
bin/dev
# or
bin/rails server
```

### Testing
```bash
bundle exec rake              # Run full test suite
bin/rails test                # Run all tests
bin/rails test test/models/event_test.rb              # Run single test file
bin/rails test test/models/event_test.rb:42           # Run single test by line number
```

Tests use Minitest with Capybara for integration tests. Test fixtures are defined in `test/fixtures/` and loaded automatically.

### Database Operations
```bash
bin/rails db:migrate          # Run pending migrations
bin/rails db:schema:load      # Load schema (faster than running all migrations)
bin/rails db:prepare          # Create database if needed, then migrate or load schema
bin/rails db:seed             # Load seed data
```

### Security Checks
```bash
bundle exec bundle-audit check --update    # Check gems for vulnerabilities
bundle exec brakeman -z                    # Static code analysis for security issues
```

## Code Architecture

### Core Models

**Event** (`app/models/event.rb`)
- Represents NWRUG meetup events
- Uses `Slugged` concern for friendly URLs
- `belongs_to :location` (optional for online events)
- Key scopes: `upcoming`, `previous`
- Special method: `Event.new_with_defaults` creates an event with the next third Thursday of the month at 6:30 PM
- Custom slug generation: combines date (formatted as "Month YEAR") + title

**Location** (`app/models/location.rb`)
- Physical venues for events
- `has_many :events`
- Requires name, street_address, city, postal_code
- Optional website field (validated as URL)

**Quiz** (`app/models/quiz.rb`)
- Uses `Slugged` concern
- Simple title/description/slug model

**User** (`app/models/user.rb`)
- Uses `has_secure_password` for authentication via bcrypt
- Basic session-based authentication (no devise/JWT)

### Slugged Concern

The `Slugged` concern (`app/models/concerns/slugged.rb`) provides automatic slug generation:
- Generates slug from `title` using `parameterize` before validation on create
- Overrides `to_param` to use slug instead of ID in URLs
- Validates slug uniqueness and presence
- Event model overrides `set_slug` to include the date in the slug

### Authentication

Simple session-based authentication without external gems:
- `SessionsController` handles sign in/out
- `ApplicationController#authorise` protects admin actions
- `ApplicationController#current_user` helper method
- Login path redirect: stores `intended_path` in flash to redirect after login
- No Devise, no JWT - just bcrypt and Rails sessions

### Controllers

**EventsController** (`app/controllers/events_controller.rb`)
- Standard CRUD operations with authentication on create/edit/update
- Index action provides both HTML and iCalendar (.ics) formats
- Uses `one_year_of_ical` method to generate iCal feed with Europe/London timezone
- Finds events by slug via `find_by!(slug: params[:id])`

**SessionsController** (`app/controllers/sessions_controller.rb`)
- Handles authentication flow
- Preserves intended redirect path through flash

### Routes

Key routes:
- Root: `pages#home`
- Events: Standard resourceful routes (index, show, new, create, edit, update)
- Quizzes: All except index and destroy
- Sessions: `/signin` (get/post), `/signout` (get)
- Many legacy slug redirects (lines 13-102) for historical event URLs

### Test Structure

Tests use Minitest with Capybara for integration testing:
- `test/test_helper.rb` configures shared test setup
- Custom helper: `TestPasswordHelper` provides `default_password` for fixtures
- Integration test helpers: `login_as(user)` and `assert_path(path)`
- All fixtures loaded automatically via `fixtures :all`
- Integration tests include Capybara DSL and auto-reset sessions

### CI/CD

GitHub Actions workflow (`.github/workflows/test-suite.yml`):
- **test** job: Sets up MySQL, loads schema, runs tests
- **lint** job: Runs bundler-audit and brakeman security checks
- Triggers on push/PR to main branch

### Deployment

Uses Kamal 2.0 for deployment (config in `.kamal/` directory, gem in `:tools` group).

## Development Notes

- When working with Event dates, remember they default to the third Thursday of each month at 6:30 PM (Europe/London timezone)
- Events can be marked as `online: true` to skip location requirement
- Event slugs include the date, so changing event dates may affect URLs
- The iCal feed includes events from the past year onwards
- Session-based auth is intentionally simple - no token refresh, no OAuth
