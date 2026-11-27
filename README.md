# Staybnb — Vacation Rental Listing Web Application

An independent Airbnb-inspired learning project built with Node.js, Express, MongoDB and EJS. It includes property listings, user authentication, reviews and Cloudinary image upload integration. Not affiliated with Airbnb.

## Technology stack

- Node.js 22.17.0 and Express
- MongoDB and Mongoose
- EJS templates
- Passport local authentication and MongoDB session storage
- Cloudinary and Multer

## Local development

Clone the repository and install dependencies:

```bash
git clone https://github.com/krushnakaale/Airbnb.git
cd Airbnb
npm ci
```

Configure a local `.env` file with `DB_URL`, `SECRET`, `CLOUD_NAME`, `CLOUD_API_KEY` and `CLOUD_API_SECRET`. Keep credentials private and out of version control.

```bash
npm start
```

Open http://localhost:8080/listings.

## Project structure

- `models/` — database models
- `routes/` and `controllers/` — application routing and logic
- `views/` — EJS templates
- `public/` — static assets

## Project status

Learning project. Automated tests are not configured in the current package scripts.
