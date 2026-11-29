<div align="center">

# Staybnb

### Vacation Rental Listing & Review Platform

**An Airbnb-inspired full-stack web application built for learning and portfolio development.**

Browse property listings, discover destinations, manage your own listings, and share reviews in a server-rendered web experience.

[![Node.js](https://img.shields.io/badge/Node.js-22-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-5-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![EJS](https://img.shields.io/badge/EJS-Templates-B4CA65?style=for-the-badge)](https://ejs.co/)
[![Cloudinary](https://img.shields.io/badge/Cloudinary-Image_Uploads-3448C5?style=for-the-badge&logo=cloudinary&logoColor=white)](https://cloudinary.com/)

[![Source Code](https://img.shields.io/badge/Source_Code-GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/krushnakaale/Airbnb)
[![Report Issue](https://img.shields.io/badge/Report_Issue-D73A49?style=for-the-badge&logo=github&logoColor=white)](https://github.com/krushnakaale/Airbnb/issues)

**Developed by [Krushna Kale](https://github.com/krushnakaale)**

</div>

---

> **Disclaimer:** Staybnb is an independent educational project inspired by vacation-rental websites. It is not affiliated with, sponsored by, or endorsed by Airbnb.

## 01 // Overview

**Staybnb** demonstrates a property-listing platform using Node.js, Express, MongoDB, EJS, Passport authentication and Cloudinary image storage. Visitors can explore listings and read reviews. Signed-in users can create and manage their own property listings, add reviews, and remove reviews they authored.

The repository implements a **listing and review application**, not a complete reservation or payment service. Booking availability, reservations, checkout and payment processing are not implemented in the current code.

## 02 // Features

| Feature | What it does |
| --- | --- |
| Property discovery | View a collection of rental-style property listings |
| Listing details | Open individual listings with descriptions, prices, images and locations |
| Live search | Search listing titles, locations and countries through a JSON search route |
| User accounts | Sign up, log in and log out using Passport Local |
| Listing management | Create, edit and delete listings after authentication |
| Ownership checks | Restrict listing edits/deletion to the listing owner |
| Reviews and ratings | Add reviews with ratings and delete reviews you authored |
| Image uploads | Upload listing images to Cloudinary |
| Feedback | Show flash messages and error pages |
| Server-side rendering | Render pages with EJS and shared layout components |

### Listing information

The MongoDB listing model includes:

- Title and description
- Price
- Location and country
- Image URL and Cloudinary public identifier
- Owner reference and associated reviews
- Optional category: `mountains`, `arctic`, `farms` or `desert`

## 03 // Application Workflow

```text
                  Visitor
                     |
                Browse Listings
                     |
               Search / View Details
                     |
                Sign Up / Log In
                     |
            +--------+--------+
            |                 |
       Manage Listings    Write Reviews
            |                 |
        Edit / Delete     Delete Own Review
            |                 |
         MongoDB + Cloudinary Storage
```

The ownership and authentication checks are implemented in Express middleware, rather than relying only on hiding actions in the interface.

## 04 // Tech Stack

| Layer | Technology |
| --- | --- |
| Runtime | Node.js |
| Server | Express 5 |
| Database | MongoDB, Mongoose |
| Templates | EJS, ejs-mate |
| Authentication | Passport, passport-local, passport-local-mongoose |
| Sessions | express-session, connect-mongo |
| Validation | Joi |
| Image management | Cloudinary, Multer |
| Frontend | HTML, CSS, JavaScript and EJS templates |
| Development | nodemon |

## 05 // Getting Started

### Prerequisites

- **Node.js 22.17.0** (version specified in `package.json`)
- npm
- A running MongoDB database or a MongoDB connection string
- Cloudinary account credentials for image-upload functionality

### 1. Clone the repository

```bash
git clone https://github.com/krushnakaale/Airbnb.git
cd Airbnb
```

### 2. Install dependencies

```bash
npm ci
```

### 3. Set environment variables

Create a `.env` file in the project root:

```dotenv
DB_URL=mongodb://127.0.0.1:27017/staybnb
SECRET=replace_with_a_long_random_session_secret
CLOUD_NAME=your_cloudinary_cloud_name
CLOUD_API_KEY=your_cloudinary_api_key
CLOUD_API_SECRET=your_cloudinary_api_secret
```

`DB_URL` and `SECRET` are required by the MongoDB/session configuration. Cloudinary credentials support property-image uploads.

**Do not commit the `.env` file or publish credentials.** Use environment variables on your deployment platform in production.

### 4. Start the server

```bash
npm start
```

Alternatively, for development with file watching:

```bash
npm run dev
```

Open **http://localhost:8080/listings** in your browser.

> **Database note:** This project does not automatically seed property listings during normal startup. If the database is empty, the listings page may initially have no properties. Sign up and create listings through the application.

### Sample data caution

The project includes `init/index.js`, but **do not run it against a database containing important data**. It connects to the hard-coded local `wanderlust` database, deletes existing listings, and inserts sample records with a hard-coded owner ID. It is not part of the safe default setup process.

## 06 // Pages & Routes

| Method | Route | Purpose |
| --- | --- | --- |
| `GET` | `/listings` | Display all listings |
| `GET` | `/listings/api/search?q=...` | Search by title, location or country |
| `GET` | `/listings/new` | New listing form (login required) |
| `POST` | `/listings` | Create a listing (login required) |
| `GET` | `/listings/:id` | Listing details and reviews |
| `GET` | `/listings/:id/edit` | Edit form (owner only) |
| `PUT` | `/listings/:id` | Update a listing (owner only) |
| `DELETE` | `/listings/:id` | Delete a listing (owner only) |
| `POST` | `/listings/:id/reviews` | Add a review (login required) |
| `DELETE` | `/listings/:id/reviews/:reviewId` | Delete your review |
| `GET / POST` | `/signup` | Register a user |
| `GET / POST` | `/login` | Log in |
| `GET` | `/logout` | Log out |

The application uses `method-override` to support `PUT` and `DELETE` requests from HTML forms.

## 07 // Project Structure

```text
Airbnb/
├── app.js                  # Express application
├── cloudConfig.js          # Cloudinary / Multer configuration
├── controllers/            # Listing, review and user handlers
├── init/                   # Sample data and database initializer
├── middleware.js           # Authentication and authorization checks
├── models/                 # Listing, review and user models
├── public/
│   ├── css/
│   ├── images/
│   └── js/                 # Frontend behavior and live search
├── routes/                 # Express routes
├── utils/                  # Error handling helpers
├── views/
│   ├── includes/           # Navbar, footer and messages
│   ├── layouts/            # Shared EJS layout
│   ├── listings/           # Listing views
│   └── users/              # Login and signup views
├── package.json
└── README.md
```

## 08 // Current Scope & Considerations

- **No booking or payments:** This code focuses on property listings, discovery, accounts and reviews.
- **Authentication and permissions:** Passport sessions and ownership middleware protect selected operations, but a production security review is still necessary.
- **Search implementation:** The backend uses MongoDB regular-expression matching. Review input escaping, resource limits and safe rendering before allowing untrusted public traffic.
- **File upload handling:** Cloudinary uploads use Multer memory storage. A public deployment should additionally enforce file size, MIME/type and upload-rate restrictions.
- **Deployment:** Add suitable production session-cookie settings, HTTPS, secrets management and monitoring before public use.
- **Testing:** The tracked `npm test` script is a placeholder that exits with an error; no automated test suite is configured.

## 09 // Possible Improvements

Ideas for future iterations, **not features currently implemented**:

- Saved properties and user wishlists
- More advanced filtering and sorting
- Image galleries for listings
- Automated route and authentication tests
- Improved accessibility and mobile experience
- Additional production security hardening

## 10 // About the Developer

**Krushna Kale — Software Developer & Technology Enthusiast**

I enjoy designing practical web applications that combine clear user experiences with structured backend development. My interests include full-stack development, JavaScript, Python, automation and building real-world software projects.

I developed **Staybnb** to strengthen my understanding of server-side rendering, REST-style routing, MongoDB data modeling, authentication, authorization, file uploads and user-generated content.

**Focus areas:** Web Development · Node.js · Backend APIs · Databases · Practical Software Solutions

<div align="center">

### Connect With Me

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/krushnakaale)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/krushnakaale)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/krushnakaale/)
[![Portfolio](https://img.shields.io/badge/Portfolio-222222?style=for-the-badge&logo=vercel&logoColor=white)](https://krushnakaale.vercel.app/)

---

**Designed & developed by [Krushna Kale](https://github.com/krushnakaale)**

*Building meaningful web experiences through continuous learning and practical development.*

</div>
