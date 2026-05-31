# Fix: "Token is not valid - admin not found or inactive" Error

## Cause
Your login token has expired or become invalid. This happens when:
- You logged in a long time ago
- The session expired
- The browser cleared the token

## Quick Fix

### Option 1: Re-login (Recommended)
1. **Open Developer Console** (F12)
2. **Run this command**:
   ```javascript
   localStorage.clear();
   location.reload();
   ```
3. You'll be redirected to login page
4. **Login again** with:
   - Username: `admin`
   - Password: `admin123`

### Option 2: Clear Browser Data
1. Press `Ctrl + Shift + Delete`
2. Select "Cookies and site data"
3. Clear data
4. Refresh the page
5. Login again

### Option 3: Hard Refresh
1. Press `Ctrl + F5` (Windows) or `Cmd + Shift + R` (Mac)
2. This clears cached data
3. Login again if redirected

## After Re-login
- You can add students ✅
- Token will be fresh and valid ✅
- All features will work ✅

## Prevention
- Don't close browser for long periods
- Re-login if you see this error
- Token expires after some time for security



