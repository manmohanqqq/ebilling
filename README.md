# Electricity Billing System

A web-based project for managing electricity billing operations. The documented functionality includes customer management, bill generation, invoice handling, payment-status tracking, and electricity-consumption visualisation.

## Features

- User authentication and Admin/User roles
- Customer registration and management
- Electricity bill generation and invoice management
- Payment-status tracking
- Power-consumption charts and analytics
- Responsive user interface

## Technology stack

| Area | Technologies |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Java, PHP |
| Database | MySQL |
| Analytics and charts | Python |

## Prerequisites

The original project setup describes the following tools:

- XAMPP or WAMP for PHP and MySQL
- Java Development Kit (JDK)
- Python for analytics and chart generation

## Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/manmohanqqq/ebilling.git
   cd ebilling
   ```

2. Create the MySQL database and import the project's `ebilling.sql` file, if present.
3. Configure the database connection in `config.php`, if that file is part of the project.
4. Start the required local services through XAMPP/WAMP.
5. Open the project's frontend entry point in a browser.

### Optional analytics commands

The previous project instructions refer to a Java server and a Python chart-generation script. If the corresponding source files are present in this repository, the commands are:

```bash
javac Server.java
java Server
python generate_charts.py
```

Check the actual filenames and project structure before running these commands.

## Usage

The documented application roles are:

**Admin**
- Manage users and customers
- Generate and track electricity bills
- Review power-consumption insights

**User**
- View electricity bills
- Check payment status
- Review consumption history

## Future improvements

- Electricity-consumption forecasting
- Online payment integration
- Mobile-friendly application experience

## Contributing

Bug reports and improvement suggestions are welcome. Please open an issue with steps to reproduce a problem or a clear description of the proposed change.

## License

Add or link a license file if you intend to distribute this project under an open-source license.
