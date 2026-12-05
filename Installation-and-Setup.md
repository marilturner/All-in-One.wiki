
# Installation and Setup

## Development Environment

All-in-One was developed using Windows, Visual Studio Code, Node.js, PowerShell, Git and Expo Go.

## Prerequisites

- Windows computer
- Visual Studio Code
- Compatible Node.js LTS release
- npm
- Git
- Expo Go compatible with the project's Expo SDK
- Trusted local Wi-Fi network

## 1. Clone the Repository

Open PowerShell.

    git clone https://github.com/marilturner/All-in-One.git
    cd All-in-One

If the project already exists locally, open the existing project instead of cloning another copy.

## 2. Install Backend Dependencies

    cd backend
    npm ci

If a lockfile is unavailable, use npm install.

## 3. Configure Backend Environment

For a new installation only, copy the example environment file.

    Copy-Item .env.example .env

Open the backend .env file and configure:

    PORT=4000
    JWT_SECRET=REPLACE_WITH_RANDOM_SECRET
    DEMO_PASSWORD=REPLACE_WITH_UNIQUE_DEMO_PASSWORD
    TAB_WARNING_MINUTES=60
    TAB_CRITICAL_MINUTES=120

Generate a random JWT secret locally:

    node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"

Use a unique demo password of at least 12 characters.

Never upload the actual environment file or its secrets to GitHub.

Do not overwrite an existing working environment file.

## 4. Initialize the Database

For a fresh local installation:

    npm run seed

The seed script creates demonstration employee accounts, products, recipes and inventory.

Existing working databases should not be reset.

Changing the demo password environment variable does not automatically update previously seeded accounts.

## 5. Start the Backend

    npm run dev

Keep this terminal running.

## 6. Test Backend Connectivity

Open another PowerShell terminal.

    Invoke-RestMethod http://localhost:4000/health

Expected mode:

    LOCAL_DEMO_MOCK_PAYMENT

Expected status:

    ok

## 7. Install Mobile Dependencies

From the main project folder:

    cd mobile
    npm ci

## 8. Configure Mobile Connectivity

Create mobile/.env using the supplied example if necessary.

    EXPO_PUBLIC_API_URL=http://YOUR_PC_LAN_IP:4000

Find the computer's IPv4 address:

    ipconfig

Replace YOUR_PC_LAN_IP with the actual local IPv4 address.

A physical iPhone must use the backend computer's local network address rather than localhost.

Both devices should use a trusted network. Expo tunneling does not automatically expose the backend API.

## 9. Start Expo

Run the following inside the mobile folder:

    npx expo start --tunnel --clear

Scan the QR code with Expo Go.

## 10. Demo Employee Accounts

| Account | Role |
|---|---|
| server@demo.local | Server |
| kitchen@demo.local | Kitchen |
| bartender@demo.local | Bartender |
| manager@demo.local | Manager |

The password is configured locally during initial database seeding.

No passwords are published in this Wiki.

## 11. Run Automated Tests

Inside backend:

    npm test

Inside mobile:

    npx tsc --noEmit

## Troubleshooting

| Problem | Solution |
|---|---|
| package.json not found | Start Expo inside mobile |
| npm.cmd not recognized | Verify Node.js is available in the terminal PATH |
| Network request failed | Check backend, network address and firewall |
| HTTP 401 | Sign out and sign in again |
| HTTP 403 | Verify the employee role |
| Navigation route error | Verify the screen file and regenerate Expo route types |
| TypeScript errors | Review the specific compiler diagnostic |
| GitHub branch behind | Fetch and review changes before synchronizing |

## Security Reminder

Do not expose the local demonstration backend as a public production service.

Do not commit:

- Actual .env files
- JWT secrets
- Employee passwords
- Authentication tokens
- Local SQLite databases
- node_modules
- Expo generated caches

## Additional Resources

- [Repository README](https://github.com/marilturner/All-in-One/blob/main/README.md)
- [Complete Build Guide](https://github.com/marilturner/All-in-One/blob/main/docs/HOW_TO_BUILD_FROM_SCRATCH.md)

[[Home]]
