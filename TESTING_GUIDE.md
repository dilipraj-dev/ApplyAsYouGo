# Testing Guide - ApplyAsYouGo

## ✅ Servers Running

- **Backend (Flask):** http://127.0.0.1:5000
- **Frontend (Next.js):** http://localhost:3000
- **MongoDB Atlas:** Connected successfully

## Chrome DevTools Testing Checklist

### 1. Open the Application
1. Open Chrome browser
2. Navigate to: http://localhost:3000
3. Press `F12` to open Chrome DevTools

### 2. Network Tab Testing

**Check Frontend-Backend Communication:**
1. Click on the **Network** tab in DevTools
2. Refresh the page (F5)
3. Look for API calls to `http://127.0.0.1:5000`
4. Verify:
   - ✓ Status codes are `200 OK` (green)
   - ✓ Response times are reasonable
   - ✓ CORS headers are present (Access-Control-Allow-Origin)

**Common API Endpoints to Test:**
- `/api/internships` - Internship listings
- `/user/login` - User authentication
- `/api/dashboard` - Dashboard data
- `/admin` - Admin panel (if applicable)

### 3. Console Tab Testing

**Check for Errors:**
1. Click on the **Console** tab
2. Look for:
   - ❌ Red errors (should be none)
   - ⚠️ Yellow warnings (note any critical ones)
   - ✓ Successful API responses

**Test API Connection (Run in Console):**
```javascript
fetch('http://127.0.0.1:5000')
  .then(res => res.text())
  .then(data => console.log('Backend Response:', data))
  .catch(err => console.error('Error:', err));
```

### 4. Application Tab Testing

**Check Storage:**
1. Click on **Application** tab
2. Check **Local Storage** for:
   - User tokens
   - Session data
3. Check **Cookies** for authentication

### 5. Functional Testing

**Test Key Features:**
- [ ] Homepage loads correctly
- [ ] User registration/login works
- [ ] Internship listings display
- [ ] Resume upload functionality
- [ ] Dashboard displays user data
- [ ] LinkedIn/Internshala scraping features

### 6. MongoDB Atlas Verification

**Backend is connected to:**
- Database: `ApplyAsYouGo`
- Cluster: `applyasyougo.ke2ntqa.mongodb.net`

**Check Database Operations:**
1. Try creating a user account
2. Check if data appears in MongoDB Atlas dashboard
3. Verify CRUD operations work

## Common Issues & Solutions

### Issue: CORS Errors
**Solution:** Backend is configured with CORS for `http://localhost:3000`

### Issue: 404 Not Found
**Solution:** Check if the API endpoint exists in backend routes

### Issue: 500 Internal Server Error
**Solution:** Check backend console logs for Python errors

### Issue: Connection Refused
**Solution:** Ensure both servers are running (check process status)

## Stop Servers

To stop the servers, use Kiro's process management or press `CTRL+C` in the terminals.

## Environment Variables

Current configuration in `SERVER/.env`:
- MONGO_URI: MongoDB Atlas connection
- FLASK_ENV: development
- JWT_SECRET: (change in production)
- GEMINI_API_KEY: Configured

---

**Status:** ✅ Both servers are running and ready for testing!
