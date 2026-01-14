[README.md](https://github.com/user-attachments/files/24615708/README.md)
# Marketplace Billing Application

An elegant Django-based billing application for marketplace users with a refined, professional interface.

## Features

- **Add Products**: Easily add products with name, price, and quantity
- **Real-time Calculations**: Automatic calculation of subtotal, tax (8%), and total
- **Elegant Design**: Beautiful, refined interface with warm earth tones and smooth animations
- **Responsive Layout**: Works seamlessly on desktop and mobile devices
- **Keyboard Support**: Press Enter to quickly add products
- **Client-side Processing**: Fast, interactive billing calculations

## Design Highlights

- **Typography**: Playfair Display serif paired with Manrope sans-serif
- **Color Palette**: Warm earth tones with bronze accents
- **Animations**: Smooth transitions, floating logo, and staggered product reveals
- **Professional Feel**: Premium invoice-style design suitable for business use

## Installation

### Prerequisites

- Python 3.8 or higher
- pip (Python package installer)

### Setup Instructions

1. **Navigate to the project directory**:
   ```bash
   cd billing_project
   ```

2. **Install Django** (if not already installed):
   ```bash
   pip install -r requirements.txt
   ```

3. **Make manage.py executable** (Unix/Mac):
   ```bash
   chmod +x manage.py
   ```

4. **Run the development server**:
   ```bash
   python manage.py runserver
   ```

5. **Access the application**:
   Open your web browser and navigate to:
   ```
   http://localhost:8000
   ```

## Project Structure

```
billing_project/
├── manage.py                    # Django management script
├── requirements.txt             # Project dependencies
├── settings.py                  # Django settings
├── main_urls.py                # Main URL routing
├── urls.py                     # App URL routing
├── views.py                    # View functions
├── __init__.py                 # Package initializer
├── templates/
│   └── billing/
│       └── index.html          # Main billing interface
└── static/                     # Static files directory
```

## Usage

1. **Add a Product**:
   - Enter the product name
   - Specify the price per unit
   - Enter the quantity
   - Click "Add" or press Enter

2. **View Your Bill**:
   - Products appear in the list with individual totals
   - The summary card shows subtotal, tax, and grand total
   - All calculations update automatically

3. **Remove Products**:
   - Click the × button next to any product to remove it
   - The bill recalculates instantly

## Technical Stack

- **Backend**: Django 4.2+
- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Styling**: Custom CSS with CSS Variables
- **Typography**: Google Fonts (Playfair Display, Manrope)
- **Animations**: CSS Animations and Transitions

## Customization

### Changing Tax Rate

Edit the tax rate in `templates/billing/index.html`:
```javascript
const tax = subtotal * 0.08;  // Change 0.08 to your desired rate
```

### Modifying Colors

Update CSS variables in the `<style>` section of `index.html`:
```css
:root {
    --primary: #2c1810;      /* Main dark color */
    --secondary: #8b6f47;    /* Secondary bronze */
    --accent: #d4a574;       /* Light accent */
    /* ... other variables */
}
```

### Adding Database Support

The current implementation uses client-side storage. To add database persistence:

1. Create Django models in a new `models.py` file
2. Update `views.py` to handle database operations
3. Run migrations: `python manage.py makemigrations && python manage.py migrate`

## Development Notes

- **No Database Required**: This version operates entirely client-side
- **CSRF Exempt**: The API endpoint is CSRF exempt for simplicity (add CSRF protection for production)
- **Static Files**: Currently minimal; expand the `static/` directory for additional assets

## Production Deployment

Before deploying to production:

1. Set `DEBUG = False` in `settings.py`
2. Change `SECRET_KEY` to a secure random value
3. Update `ALLOWED_HOSTS` with your domain
4. Add CSRF protection to forms
5. Configure static files serving
6. Use a production-grade server (Gunicorn, uWSGI)
7. Set up HTTPS

## Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## License

This project is provided as-is for educational and commercial use.

## Support

For issues or questions about Django setup, refer to the official Django documentation:
https://docs.djangoproject.com/
