Gator
Gator is a command-line interface (CLI) tool designed for managing and aggregating RSS feeds. It allows users to track their favorite blogs, follow feeds, and stay updated, all from the terminal.

Prerequisites
To build and run Gator, you will need the following installed:

Go (version 1.22 or higher)

PostgreSQL (for storing user data and feed subscriptions)

Installation
You can install the gator binary directly to your $GOPATH/bin directory by running:

Bash
go install .
Setup & Configuration
Database: Ensure your PostgreSQL server is running. Create a database named gator.

Configuration: Gator looks for a configuration file at ~/.gatorconfig.json. Create this file with the following structure:

JSON
{
  "db_url": "postgres://username:password@localhost:5432/gator",
  "current_user_name": "your_username"
}
Usage
Once installed, you can use the gator binary to manage your feeds:

gator register <username>: Create a new user account.

gator login <username>: Switch to a different user.

gator addfeed <name> <url>: Add a new RSS feed to the system.

gator follow <url>: Start following an existing feed.

gator following: List all feeds the current user is following.

gator feeds: List all available feeds in the system.

Development
To run the project during development without building the binary:

Bash
go run . <command>