# TernAwake APK Download Webpage

This folder contains the download webpage for TernAwake APK.

## 1. Build the APK

Run this command from the project root:

```powershell
dotnet publish -f net10.0-android -c Release -p:AndroidPackageFormat=apk
```

Your compiled APK will be created at:
```
bin\Release\net10.0-android\publish\com.ternawake.app-Signed.apk
```
(or `com.ternawake.app.apk`)

## 2. Copy the APK for Download

Copy and rename the generated `.apk` into this folder as `TernAwake.apk`:

```powershell
Copy-Item "bin\Release\net10.0-android\publish\*Signed.apk" "website\TernAwake.apk"
Copy-Item "bin\Release\net10.0-android\publish\*Signed.apk" "docs\TernAwake.apk"
```

## 3. How to Host for Free

### Option A: GitHub Pages (Recommended - 100% Free)
1. Commit and push your code to your GitHub repository.
2. In your GitHub repo, go to **Settings** > **Pages**.
3. Under **Branch**, select `main` and choose the `/docs` folder.
4. Click **Save**.
5. Your webpage will be live at `https://<your-username>.github.io/<your-repo>/` within 60 seconds!

### Option B: Netlify Drop (Instant Drag & Drop)
1. Go to [app.netlify.com/drop](https://app.netlify.com/drop).
2. Drag and drop the `website` folder.
3. You will immediately get a live public URL.

### Option C: Test Locally
Simply double-click `index.html` in your web browser!
