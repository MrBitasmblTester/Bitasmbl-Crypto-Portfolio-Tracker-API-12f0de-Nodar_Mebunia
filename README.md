# Bitasmbl-Crypto-Portfolio-Tracker-API-12f0de-Nodar_Mebunia

## Description
Build a RESTful API that allows users to track their cryptocurrency investments by fetching live prices, calculating portfolio value, and recording transactions. This project focuses on building secure endpoints, data persistence, and integrating third-party APIs.

## Tech Stack
- Kotlin

## Requirements
- Persist user portfolios and transactions using a database
- Fetch live crypto data from public API (CoinGecko, Binance, etc.)
- Implement secure authentication using JWT or similar mechanism

## Installation
Follow these steps to set up the project locally.

1. Clone the repository (using the provided repo owner username):

   git clone https://github.com/MrBitasmblTester/Crypto-Portfolio-Tracker-API.git
   cd Crypto-Portfolio-Tracker-API

2. Ensure a Java Development Kit (JDK) is installed (JDK 11+ recommended). Verify with:

   java -version

3. Build the project using the Gradle wrapper (common for Kotlin projects). From the project root run:

   ./gradlew build

   If a Gradle wrapper is not present, install Gradle or use your preferred Kotlin build tool.

4. Environment variables

   The application requires environment variables to connect to a database and to sign JWTs. Set the following in your shell or in a .env file consumed by your environment:

   - DATABASE_URL - the JDBC connection string for your database (e.g. jdbc:postgresql://localhost:5432/crypto_db)
   - JWT_SECRET - a secure secret used to sign and verify JWT tokens

   Example (Unix/macOS):

   export DATABASE_URL="jdbc:postgresql://localhost:5432/crypto_db"
   export JWT_SECRET="your-secure-jwt-secret"

   Note: Public crypto price APIs such as CoinGecko typically do not require an API key. If you choose a provider that requires credentials, add corresponding environment variables as needed.

## Usage
Instructions below show minimal steps to run the Kotlin backend and connect it to a running database.

1. Ensure your database is running and DATABASE_URL is set.

2. Start the application using the Gradle wrapper (common pattern for Kotlin projects):

   ./gradlew run

   Or build a JAR and run it directly:

   ./gradlew build
   java -jar build/libs/*-all.jar

3. The API will start on the configured port (set via environment or default in the application). You can then authenticate, record transactions, and query portfolio value.

4. To fetch live prices, the backend will call a public crypto API (for example CoinGecko). No additional client setup is required unless the chosen provider requires credentials.

## Implementation Steps
1. Initialize a Kotlin project with a build tool (Gradle recommended). Create a main application entrypoint.
2. Add dependencies for an HTTP server, JSON serialization, a JDBC-compatible database driver, and a JWT library. (Add concrete libraries in the project as appropriate.)
3. Create database schema and migrations for users, portfolios (holdings), and transactions. Include indices for common queries.
4. Implement secure user registration and login endpoints that produce JWTs. Store passwords hashed using a secure algorithm.
5. Implement middleware to validate JWTs on protected endpoints and inject authenticated user context for handlers.
6. Implement transaction endpoints to create, update, and list transactions for a user, persisting them to the database.
7. Implement portfolio calculation logic that aggregates transactions into current holdings (by symbol and quantity) and computes portfolio value by fetching latest prices.
8. Integrate with a public crypto price provider (e.g., CoinGecko or Binance HTTP API). Implement an HTTP client that requests live prices and parses responses.
9. Implement endpoints to return live price data and to return computed portfolio value (portfolio aggregation + latest price lookup).
10. Add data persistence using JDBC or an ORM of your choice; use connection pooling for production readiness.
11. Add configuration support for DATABASE_URL and JWT_SECRET and any provider-specific configuration required for price APIs.
12. Write unit and integration tests for authentication, transaction persistence, and portfolio valuation logic. Add basic error handling and input validation.

## API Endpoints (Optional)
- POST /auth/register
  - Register a new user and store credentials (returns user id or error).

- POST /auth/login
  - Authenticate user credentials and return a JWT access token.

- GET /portfolio
  - Protected. Return current holdings aggregated from transactions for the authenticated user.

- GET /portfolio/value
  - Protected. Return the current portfolio value using live prices fetched from a public API.

- POST /transactions
  - Protected. Record a buy/sell transaction for the authenticated user (symbol, quantity, price, timestamp).

- GET /transactions
  - Protected. List transactions for the authenticated user (with optional filters by symbol or date range).

- GET /prices?symbols={comma-separated-symbols}
  - Fetch live prices for requested symbol(s) from the configured public API provider.