# Ridges Prep App

A desktop application designed to make preparing for summer camp easier, more organized, and more collaborative for Ridges counselors.

The Ridges Prep App brings together the tools and resources counselors need to plan meals, organize hiking routes, prepare equipment, and get ready for a successful summer at camp.

## About the Project

Preparing for camp involves keeping track of a lot of moving pieces. From planning meals for large groups to organizing hiking routes and remembering essential equipment, having everything in one place makes a big difference.

The Ridges Prep App was created to simplify that process by providing counselors with one centralized place to organize camp preparations, access useful resources, and share information.

This project was developed with the goal of making camp preparation easier for both returning and new Ridges counselors.

## Features

### Dashboard
- Centralized home screen for navigating the application.
- Quick access to general information, menus, and hiking routes.

### Meal Planning
- Create, edit, and organize meals.
- Track ingredients, quantities, and serving sizes.
- Add preparation and cooking instructions.
- Categorize meals by breakfast, lunch, dinner, snacks, and desserts.
- Organize meals using tags and custom labels.
- Account for camper accommodations and dietary needs.
- Calculate ingredient quantities based on group size.

### Menu Planning
- Build weekly camp menus.
- Organize meals by day and meal type.
- View previously created menus.
- Reference past menus when planning future weeks.

### Hiking Routes
- Create and organize hiking routes.
- Add starting points, endpoints, and stops along a route.
- Identify points of interest, campsites, and evacuation locations.
- View routes on an interactive map.
- Track mileage and elevation information.
- Organize routes by camper age group.
- Specify transportation and drop-off information.

### Counselor Resources
A centralized collection of helpful camp resources, including:

- **Gear:** Equipment information, packing resources, and gear maintenance notes.
- **Sundays:** Resources and tips for Sunday camp activities.
- **Tips & Tricks:** Helpful advice and information for counselors.

### Data Storage
- Stores application data locally on the computer.
- Maintains information between application sessions.
- Supports organized storage of meals, menus, routes, and counselor resources.

## Technologies Used

| Technology | Purpose |
|---|---|
| React | User interface |
| JavaScript | Application functionality |
| Electron | Desktop application framework |
| HTML & CSS | Structure and styling |
| Leaflet | Interactive maps |
| OpenRouteService | Hiking route and elevation data |
| Node.js | Backend functionality and file operations |
| Electron Forge | Application packaging and distribution |

## Getting Started

### Prerequisites

Before running the application, make sure you have installed:

- [Node.js](https://nodejs.org/)
- npm (included with Node.js)
- Git

### Installation

1. Clone the repository:

   ```bash
   git clone github.com/morgandell/Ridges-prep-app
   ```

2. Navigate into the project directory:

   ```bash
   cd ridges-prep-app
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

4. Start the application:

   ```bash
   npm start
   ```

### Building the Application

The application uses Electron Forge to package and distribute desktop builds.

To package the application:

```bash
npm run package
```

To create distributable installers:

```bash
npm run make
```

The generated application and installers will be available in the `out` directory.

## Project Structure

The project is organized into several main areas:

```text
ridges-prep-app/
├── assets/             # Application assets and icons
├── src/
│   ├── components/     # Reusable React components
│   ├── pages/          # Application pages
│   └── ...
├── main.js             # Electron main process
├── package.json        # Project configuration and dependencies
└── README.md
```

*Note: This is a simplified overview of the project structure.*

## Configuration

Some application features rely on external services, such as OpenRouteService, for route information.

An API key may be required for route-related functionality. Configure the appropriate API credentials before using those features.

## Future Improvements

Potential areas for future development include:

- Additional counselor collaboration tools.
- Expanded meal planning and menu management.
- More detailed hiking route information.
- Additional camp resources and planning tools.
- Improved data sharing and synchronization.

## Acknowledgments

Created for the Ridges counselor community with the hope of making camp preparation a little easier and helping counselors spend less time organizing and more time enjoying summer at camp.

**Built with appreciation for the Ridges community!**
