# Amigo Secreto App

A Ruby on Rails application for managing Secret Friend (Amigo Secreto) gift exchange campaigns. Users can create campaigns, add members, and the system will automatically assign secret pairs and send email notifications.

## Features

- User authentication with Devise
- Campaign management (create, view, manage campaigns)
- Member management (add members to campaigns)
- Automatic secret friend assignment
- Email notifications via Sidekiq background jobs
- Modern UI with Materialize CSS
- Docker support for easy deployment

## Tech Stack

- **Ruby**: 2.4
- **Rails**: 5.0.1
- **Database**: PostgreSQL 9.5
- **Background Jobs**: Sidekiq 5.0
- **Cache/Queue**: Redis 3.2
- **UI Framework**: Materialize CSS
- **Web Server**: Puma

## System Dependencies

- Ruby 2.4
- PostgreSQL 9.5+
- Redis 3.2+
- Node.js 8.x
- Yarn

## Installation

### Using Docker (Recommended)

1. Clone the repository:
```bash
git clone https://github.com/touridev/amigo-secret-app
cd amigo-secret-app
```

2. Build and start the containers:
```bash
docker-compose up --build
```

This will start:
- PostgreSQL database
- Redis server
- Rails application (port 3000)
- Sidekiq worker for background jobs
- Mailcatcher for email testing (ports 1025, 1080)

### Manual Installation

1. Install dependencies:
```bash
bundle install
yarn install
```

2. Set up the database:
```bash
rails db:create
rails db:migrate
```

3. Start Redis (required for Sidekiq):
```bash
redis-server
```

4. Start the Rails server:
```bash
rails server
```

5. In a separate terminal, start Sidekiq:
```bash
bundle exec sidekiq -q emails
```

## Configuration

### Environment Variables

The application requires the following environment variables for email functionality:

- `SMTP_USER`: Gmail username for sending emails
- `SMTP_PASSWORD`: Gmail password or app-specific password

Set these in your environment or in a `.env` file (not included in the repository for security).

### Database Configuration

Database configuration is located in `config/database.yml`. For Docker, the database connection is automatically configured via docker-compose.

## Database Setup

### Create the database:
```bash
rails db:create
```

### Run migrations:
```bash
rails db:migrate
```

### Seed the database (if seed file exists):
```bash
rails db:seed
```

## Running the Application

### Development

1. Start Redis:
```bash
redis-server
```

2. Start the Rails server:
```bash
rails server
# or
bundle exec puma -C config/puma.rb
```

3. Start Sidekiq (in a separate terminal):
```bash
bundle exec sidekiq -q emails
```

The application will be available at `http://localhost:3000`

### Production (Docker)

Use the production docker-compose file:
```bash
docker-compose -f docker-compose-prod.yml up --build
```

## Testing

The application uses RSpec for testing. Run tests with:

```bash
bundle exec rspec
```

## Project Structure

- `app/models/`: Campaign, Member, User models
- `app/controllers/`: Campaigns, Members, Pages, Registrations controllers
- `app/jobs/`: Background job definitions
- `app/mailers/`: Email templates and logic
- `app/services/`: Business logic services
- `config/`: Application configuration
- `db/`: Database migrations and schema

## Services

- **PostgreSQL**: Main database
- **Redis**: Used by Sidekiq for job queuing
- **Sidekiq**: Background job processor for sending emails
- **Mailcatcher**: Email testing tool (development only)

## Deployment

The application includes Docker configuration for easy deployment:

- `dockerfile`: Main application container
- `Dockerfile-nginx`: Nginx configuration (if needed)
- `docker-compose.yml`: Development environment
- `docker-compose-prod.yml`: Production environment

For production deployment, ensure:
1. Environment variables are properly set
2. Database is migrated
3. Redis is accessible
4. SMTP credentials are configured

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request
