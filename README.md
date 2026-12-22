
# Starbucks Application

A responsive Starbucks-inspired web application built with React. The project recreates key storefront experiences, including the dashboard, gift cards, ordering, payment, store, and search sections.

## Features

- Responsive desktop, tablet, and mobile navigation
- Starbucks-style dashboard with promotional banners
- Handcrafted drink and coffee curations
- Barista recommendations carousel
- Coffee culture content section
- Routes for gift cards, ordering, payments, stores, and search
- Dockerized development setup
- Jenkins pipeline for building and publishing a Docker image

## Tech Stack

- React 18
- React Router DOM
- Tailwind CSS
- Swiper
- React Icons
- Create React App
- Docker
- Jenkins

## Application Routes

| Route | Page |
| --- | --- |
| `/dashboard` | Home dashboard |
| `/giftcards` | Gift cards |
| `/ordering` | Ordering |
| `/pay` | Payments |
| `/store` | Store |
| `/search` | Search |

The root URL (`/`) redirects to `/dashboard`.

## Prerequisites

- Node.js 16 or later
- npm
- Docker, if running the app in a container
- Jenkins and Docker, if using the CI/CD pipeline

## Local Development

1. Clone the repository:

   ```bash
   git clone https://github.com/uttamkamar/starbucks.git
   cd Starbucks-Application
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Start the development server:

   ```bash
   npm start
   ```

4. Open `http://localhost:3000` in your browser.

## Available Scripts

### `npm start`

Runs the app in development mode.

### `npm test`

Starts the test runner in interactive watch mode.

### `npm run build`

Creates an optimized production build in the `build` directory.

### `npm run eject`

Ejects the Create React App configuration. This is a permanent operation and is not normally required.

## Docker

Build the Docker image:

```bash
docker build -t starbucks .
```

Run the container:

```bash
docker run --rm -p 3000:3000 starbucks
```

The application will be available at `http://localhost:3000`.

## Jenkins Pipeline

The `Jenkinsfile` runs the following stages:

1. Clean the Jenkins workspace
2. Check out the `main` branch
3. Install npm dependencies
4. Build the Docker image
5. Tag the image as `uttamkamar/starbucks:latest`
6. Push the image to Docker Hub

Before running the pipeline, configure Jenkins with:

- JDK 17
- Node.js 16
- Docker access on the Jenkins agent
- A Docker Hub credential named `docker`

Linux setup examples are included in:

- `1st-jenkins.sh`
- `2nd-docker.sh`

## Project Structure

```text
src/
  assests/       Images and custom font files
  components/    Shared header and footer components
  data/          Static menu and promotional content
  pages/         Dashboard, gift, order, pay, store, and search views
  App.js         Application routes
  App.css        Application styles
  index.css      Global styles
public/          Public web assets
Dockerfile       Container configuration
Jenkinsfile      CI/CD pipeline
tailwind.config.js
```

## Testing

Run the test suite with:

```bash
npm test
```
