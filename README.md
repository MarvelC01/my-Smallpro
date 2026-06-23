# Sales Page Builder

A web application that allows users to create, customize, and publish professional sales pages without writing code. Users can choose from pre-built templates, manage their content through an intuitive dashboard, and instantly generate unique sales page URLs.

## 🚀 Features

### Authentication

* User registration and login
* Secure account management
* Personalized dashboard

### Sales Page Creation

* Create unlimited sales pages
* Choose from multiple pre-built templates
* Preview templates before selection
* Automatic page generation

### Dynamic URL Generation

Each sales page receives a unique URL structure:

```text
/store/page-name
```

Example:

```text
/store/topg-course
/store/my-product-launch
```

### Content Management System (CMS)

Users can customize their sales pages through a built-in CMS:

* Edit headings and text content
* Update product descriptions
* Replace images
* Upload images directly from device storage
* Modify call-to-action sections
* Save changes instantly

### Template System

* Multiple professionally designed templates
* Template preview functionality
* Easy template selection process
* Consistent responsive design

## 🛠 Tech Stack

### Frontend

* HTML
* CSS
* JavaScript

### Backend

* Node.js
* Express.js

### Database

* MongoDB

### Storage

* File system storage for generated pages
* Image upload management

## 📂 Project Structure

```text
project-root/
│
├── store/
│   ├── user-page-1/
│   ├── user-page-2/
│   └── ...
│
├── public/
├── views/
├── routes/
├── controllers/
├── models/
├── uploads/
├── package.json
└── README.md
```

## ⚙️ How It Works

1. User creates an account.
2. User logs into the dashboard.
3. User clicks "Create Sales Page".
4. User previews available templates.
5. User selects a template.
6. A unique folder is automatically generated inside the `/store` directory.
7. The folder name becomes part of the page URL.
8. User accesses the CMS dashboard.
9. User edits text, images, and content.
10. Changes are saved and reflected on the live sales page.

## 🎯 Use Cases

* Product launches
* Digital product sales
* Online courses
* Coaching services
* Event promotions
* Affiliate marketing pages

## 🔮 Future Improvements

* Custom domain support
* Analytics dashboard
* SEO optimization tools
* Drag-and-drop page builder
* Payment gateway integration
* A/B testing
* Additional templates
* Team collaboration features

## 👨‍💻 Author

Developed by [Your Name]

## 📄 License

This project is licensed under the MIT License.
