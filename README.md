# Sri Velan Blue Metal - Website

A modern Django website for Sri Velan Blue Metal, a blue metal aggregate supplier.

## Features

- **Home Page**: Showcases company capabilities and highlights
- **Products Page**: Displays available blue metal products (12mm, 20mm, 40mm)
- **About Page**: Company information and customer benefits
- **Contact Page**: Contact form and company details

## Project Structure

```
.
├── config/              # Django project configuration
│   ├── settings.py      # Project settings
│   ├── urls.py          # Main URL configuration
│   ├── wsgi.py          # WSGI configuration
│   └── asgi.py          # ASGI configuration
├── core/                # Main Django app
│   ├── views.py         # View functions
│   ├── urls.py          # App URL patterns
│   └── apps.py          # App configuration
├── templates/           # HTML templates
│   ├── base.html        # Base template
│   ├── home.html        # Home page
│   ├── products.html    # Products page
│   ├── about.html       # About page
│   └── contact.html     # Contact page
├── static/              # Static files
│   └── css/
│       └── style.css    # Main stylesheet
├── manage.py            # Django management script
└── requirements.txt     # Python dependencies

```

## Setup Instructions

1. **Install Python** (3.8 or higher)

2. **Create a virtual environment** (recommended):
   ```bash
   python -m venv venv
   ```

3. **Activate the virtual environment**:
   - Windows: `venv\Scripts\activate`
   - Linux/Mac: `source venv/bin/activate`

4. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

5. **Run migrations**:
   ```bash
   python manage.py migrate
   ```

6. **Create a superuser** (optional, for admin access):
   ```bash
   python manage.py createsuperuser
   ```

7. **Run the development server**:
   ```bash
   python manage.py runserver
   ```

8. **Access the website**:
   - Open your browser and go to: `http://127.0.0.1:8000/`

## Development

- The project uses Django 4.2+
- Templates are located in the `templates/` directory
- Static files (CSS, JS, images) are in the `static/` directory
- The main app logic is in the `core/` directory

## Notes

- Update `SECRET_KEY` in `config/settings.py` for production
- Set `DEBUG = False` and configure `ALLOWED_HOSTS` for production
- The contact form currently shows a success message. You can extend it to send emails or save to database.

