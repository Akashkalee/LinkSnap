# 🚀 Quick Start Guide - LinkSnap URL Shortener

## Current Status
✅ **Server is RUNNING** at http://127.0.0.1:8000/

## Immediate Actions You Can Take

### 1. View the Home Page
Open your browser and go to:
```
http://127.0.0.1:8000/
```

You'll see:
- Beautiful hero section with "Shorten URLs with Style"
- URL input form
- Advanced options (custom code, expiration)
- Feature cards showcasing capabilities

### 2. Create Your First Short URL

**Basic Usage:**
1. Enter a long URL (e.g., `https://www.example.com/very/long/url/path`)
2. Click "Shorten"
3. Get your short URL instantly!

**Advanced Usage:**
1. Click "⚙️ Advanced Options"
2. Enter a custom short code (e.g., "mylink")
3. Set expiration in days (e.g., "30")
4. Click "Shorten"

### 3. View Your Dashboard
```
http://127.0.0.1:8000/dashboard/
```

See:
- Total URLs created
- Total clicks received
- Active URLs count
- List of all your shortened URLs
- Click statistics for each URL

### 4. Test URL Redirection

After creating a short URL, visit it:
```
http://127.0.0.1:8000/abc123
```
(Replace `abc123` with your actual short code)

You'll be automatically redirected to the original URL, and the click will be tracked!

### 5. Generate QR Codes

From the dashboard or result page:
1. Click "📱 QR Code" button
2. A QR code image will open in a new tab
3. Right-click to save the image
4. Share the QR code for mobile scanning

## Server Management

### Stop the Server
Press `Ctrl+C` in the terminal where the server is running

### Start the Server Again
```bash
cd "c:\Users\akash\OneDrive\Desktop\url shortener"
python manage.py runserver
```

### Create Admin Account (Optional)
```bash
python manage.py createsuperuser
```
Then access admin at: http://127.0.0.1:8000/admin/

## Testing the Application

### Test Case 1: Basic URL Shortening
1. Go to home page
2. Enter: `https://www.google.com`
3. Click Shorten
4. Copy the short URL
5. Visit the short URL → Should redirect to Google

### Test Case 2: Custom Short Code
1. Go to home page
2. Enter URL: `https://github.com`
3. Click "Advanced Options"
4. Custom code: `github`
5. Click Shorten
6. Visit: `http://127.0.0.1:8000/github` → Should redirect to GitHub

### Test Case 3: URL Expiration
1. Create a URL with expiration = 1 day
2. Check dashboard - should show expiration date
3. After expiration, visiting the link shows "Link Expired" page

### Test Case 4: Analytics
1. Create a short URL
2. Visit it multiple times
3. Check dashboard - click count should increase
4. Click "📊 Stats" to see detailed analytics

## Features to Explore

### ✨ UI Features
- **Glassmorphism**: Notice the frosted glass effect on cards
- **Animations**: Watch elements fade and slide in
- **Hover Effects**: Hover over buttons and cards
- **Particles**: See floating particles in the background
- **Gradients**: Observe smooth color transitions

### 🔧 Functional Features
- **Copy to Clipboard**: One-click URL copying
- **QR Code Generation**: Instant QR code creation
- **Click Tracking**: Real-time analytics
- **URL Validation**: Automatic URL format checking
- **Error Handling**: Friendly error messages
- **Responsive Design**: Try on different screen sizes

## API Testing (Optional)

### Create URL via API
```bash
curl -X POST http://127.0.0.1:8000/api/create/ \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com", "custom_code": "test"}'
```

### Get Statistics
```bash
curl http://127.0.0.1:8000/api/stats/test/
```

### Delete URL
```bash
curl -X DELETE http://127.0.0.1:8000/api/delete/test/
```

## Troubleshooting

### Server Not Starting?
```bash
# Check if port 8000 is in use
netstat -ano | findstr :8000

# Use a different port
python manage.py runserver 8080
```

### Database Issues?
```bash
# Reset database
del db.sqlite3
python manage.py migrate
```

### Template Not Found?
Check that templates are in:
```
shortener/templates/shortener/
```

## File Locations

- **Main Code**: `shortener/views.py`, `shortener/models.py`
- **Templates**: `shortener/templates/shortener/`
- **Settings**: `urlshortener/settings.py`
- **Database**: `db.sqlite3`
- **Documentation**: `README.md`, `PROJECT_SUMMARY.md`

## Next Steps

1. ✅ Test the application thoroughly
2. ✅ Create some sample URLs
3. ✅ Explore the dashboard
4. ✅ Try the QR code feature
5. ✅ Check the admin panel
6. 📝 Customize colors/styling if desired
7. 🚀 Deploy to production when ready

## Need Help?

- Check `README.md` for detailed documentation
- Check `PROJECT_SUMMARY.md` for feature overview
- Review code comments in `views.py` and `models.py`
- Check Django documentation: https://docs.djangoproject.com/

---

**Enjoy your new URL shortener! 🎉**
