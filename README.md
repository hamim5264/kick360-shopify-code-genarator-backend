# Kick360 Shopify Backend

A robust Django REST Framework backend service for seamless Shopify store integration. This project manages Shopify OAuth authentication, product synchronization, order processing, and automated access code generation for the Kick360 application.

## 🚀 Features

- **Shopify OAuth Integration**: Secure authentication and authorization with Shopify stores
- **Product Management API**: Fetch and manage products from connected Shopify stores
- **Order Webhook Processing**: Automatic handling of paid orders with webhook support
- **Access Code Generation**: Generate and manage unique access codes for customers
- **Email Notifications**: Automated email delivery of access codes to customers via SendGrid
- **API Documentation**: Interactive Swagger/Redoc documentation
- **RESTful API**: Clean, well-structured API endpoints
- **Production Ready**: Configured with Gunicorn, WhiteNoise, and PostgreSQL support

## 📋 Prerequisites

- Python 3.8 or higher
- pip (Python package manager)
- PostgreSQL (for production) or SQLite (for development)
- Shopify App credentials (API Key & Secret)
- SendGrid API key (for email notifications)

## 🔧 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/kick360-shopify-backend.git
cd kick360-shopify-backend
```

### 2. Create a Virtual Environment

```bash
python -m venv venv

# On Windows
venv\Scripts\activate

# On macOS/Linux
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Environment Configuration

Create a `.env` file in the project root and add your configuration:

```env
SECRET_KEY=your-secret-key-here
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1
DATABASE_URL=sqlite:///db.sqlite3

# Shopify Configuration
SHOPIFY_API_KEY=your-shopify-api-key
SHOPIFY_API_SECRET=your-shopify-api-secret
SHOPIFY_REDIRECT_URI=http://localhost:8000/api/callback/

# SendGrid Configuration
SENDGRID_API_KEY=your-sendgrid-api-key
SENDGRID_FROM_EMAIL=noreply@kick360.com
```

### 5. Apply Migrations

```bash
python manage.py migrate
```

### 6. Create a Superuser (Optional)

```bash
python manage.py createsuperuser
```

### 7. Run the Development Server

```bash
python manage.py runserver
```

Visit `http://localhost:8000` to see "Kick360 Backend is Live 🚀"

## 📚 API Endpoints

### Authentication & Installation

**POST** `/api/install/`
- Initiates Shopify OAuth flow
- Parameters: `shop` (store domain)
- Returns: Redirect to Shopify authorization

**GET** `/api/callback/`
- Handles OAuth callback from Shopify
- Stores access token securely
- Parameters: `shop`, `code`

### Products

**GET** `/api/products/`
- Retrieve all products from connected Shopify store
- Returns: JSON array of products

### Access Codes

**GET** `/api/access-codes/`
- Retrieve access codes
- Query Parameters: `email` (optional - filter by email)
- Returns: List of access codes with status

### Webhooks

**POST** `/api/webhooks/order-paid/`
- Handles Shopify order paid webhook
- Automatically generates and emails access code
- Request Body: Shopify order data (JSON)

## 🔄 Workflow

```
1. Store Owner → Installs App → OAuth Flow
2. Authorization → Access Token Stored
3. Customer Purchase → Shopify Webhook
4. Access Code Generated → Email Sent
5. Customer Uses Code → Creates Account
```

## 🏗️ Project Structure

```
kick360-shopify-backend/
├── shopify_app/
│   ├── models.py              # Database models (ShopifyStore, AccessCode)
│   ├── views.py               # API views
│   ├── serializers.py         # DRF serializers
│   ├── urls.py                # URL routing for shopify_app
│   ├── shopify_service.py     # Shopify API client
│   ├── webhooks.py            # Webhook handlers
│   ├── utils.py               # Utility functions
│   └── migrations/            # Database migrations
├── shopify_dummy/
│   ├── settings.py            # Django settings
│   ├── urls.py                # Root URL configuration
│   ├── wsgi.py                # WSGI application
│   └── asgi.py                # ASGI application
├── manage.py                  # Django management script
├── requirements.txt           # Python dependencies
├── build.sh                   # Build script
└── README.md                  # This file
```

## 📦 Dependencies

- **Django** 6.0.3 - Web framework
- **Django REST Framework** 3.16.1 - REST API toolkit
- **drf-yasg** 1.21.15 - Swagger/OpenAPI documentation
- **psycopg2-binary** 2.9.11 - PostgreSQL adapter
- **python-dotenv** 1.2.2 - Environment variable management
- **sendgrid** 6.12.5 - Email service
- **Gunicorn** 25.3.0 - Production server
- **WhiteNoise** 6.12.0 - Static file serving
- **requests** 2.32.5 - HTTP client

## 🚀 Deployment

### Using the Build Script

```bash
chmod +x build.sh
./build.sh
```

This script will:
- Install dependencies from requirements.txt
- Collect static files
- Run database migrations

### Environment Setup for Production

Set appropriate environment variables:
- `DEBUG=False`
- `ALLOWED_HOSTS=yourdomain.com,www.yourdomain.com`
- `DATABASE_URL=postgresql://user:password@localhost:5432/kick360`
- `SECRET_KEY=your-secure-random-key`

### Running with Gunicorn

```bash
gunicorn shopify_dummy.wsgi:application --bind 0.0.0.0:8000 --workers 4
```

## 📖 API Documentation

Once the server is running, access interactive API documentation:

- **Swagger UI**: `http://localhost:8000/swagger/`
- **ReDoc**: `http://localhost:8000/docs/`
- **Admin Panel**: `http://localhost:8000/admin/`

## 🔐 Security Considerations

- Never commit `.env` files or sensitive credentials
- Use environment variables for all secrets
- Implement rate limiting for production
- Enable CORS only for trusted domains
- Use HTTPS in production
- Regularly rotate API keys and access tokens
- Validate all webhook signatures from Shopify

## 🛠️ Development

### Running Tests

```bash
python manage.py test shopify_app
```

### Database Management

```bash
# Make migrations
python manage.py makemigrations

# Apply migrations
python manage.py migrate

# Reset database (development only)
python manage.py flush
```

### Code Style

Follow PEP 8 guidelines and Django best practices:
- Use meaningful variable and function names
- Write docstrings for complex functions
- Keep views lean and move logic to services
- Use serializers for data validation

## 🐛 Troubleshooting

### Migration Issues
```bash
python manage.py migrate shopify_app
```

### Static Files Not Loading
```bash
python manage.py collectstatic --clear --noinput
```

### Database Connection Error
- Check `DATABASE_URL` environment variable
- Verify PostgreSQL is running (if using production DB)
- Ensure database credentials are correct

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## 👨‍💻 Developer

**MD. ABDUL HAMIM LEON**  
*Flutter Developer | AI | Automation | Django Engineering*  
Smart mobile applications powered by AI & scalable backend systems

### Follow Me

- **Personal Portfolio**: https://hamim-info.vercel.app/
- **Business Inquiry**: https://devengine-three.vercel.app/

---

**Project Status**: Active Development  
**Last Updated**: May 2026

For issues, feature requests, or collaboration inquiries, please reach out through the contact channels above.
