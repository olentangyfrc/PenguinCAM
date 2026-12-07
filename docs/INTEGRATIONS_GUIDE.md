# PenguinCAM Integrations Guide

**Complete guide to setting up the Onshape integration**

---

## Table of Contents

1. [Onshape Integration](#onshape-integration)
   - [Creating OAuth Application](#creating-onshape-oauth-application)
   - [Configuring PenguinCAM](#configuring-penguincam-for-onshape)
   - [Browser Extension Setup](#onshape-browser-extension)
   - [Testing Onshape Import](#testing-onshape-import)
2. [Troubleshooting](#troubleshooting)

---

## Onshape Integration

PenguinCAM integrates with Onshape to:
- ✅ Export DXF files directly from Part Studios
- ✅ Auto-detect the top face of parts
- ✅ Streamline workflow (no manual DXF export)

### Creating Onshape OAuth Application

#### Step 1: Access Developer Portal

1. Log in to Onshape: https://cad.onshape.com
2. Click your profile picture (top-right)
3. Select **"Preferences"**
4. Navigate to: **"API & Developer Settings"** tab
5. Scroll to **"OAuth applications"** section

#### Step 2: Create New OAuth App

Click **"Create new OAuth application"**

**Application Name:** `PenguinCAM`  
(This is what users see during authorization)

**Primary Format:** `JSON`

**Redirect URLs:** Add these two:
```
https://penguincam.popcornpenguins.com/onshape/oauth/callback
http://localhost:6238/onshape/oauth/callback
```

**Important:**
- First URL: Your production domain
- Second URL: For local testing (optional)
- Replace `penguincam.popcornpenguins.com` with your actual domain

**Permissions:**
- ☑️ **Read documents** (required)
- ☑️ **Read user info** (required)

Click **"Create application"**

#### Step 3: Save Credentials

After creation, you'll see:
- **Client ID:** Long alphanumeric string
- **Client Secret:** Another long string

**Critical:** Copy both immediately! The secret won't be shown again.

Click **"Show"** next to Client Secret to reveal it, then copy.

---

### Configuring PenguinCAM for Onshape

Add these environment variables in Railway:

```bash
ONSHAPE_CLIENT_ID=your-onshape-client-id
ONSHAPE_CLIENT_SECRET=your-onshape-client-secret
BASE_URL=https://penguincam.popcornpenguins.com
```

**Replace:**
- `your-onshape-client-id` with actual Client ID from Onshape
- `your-onshape-client-secret` with actual Client Secret
- Domain with your actual domain

Railway will automatically redeploy with new variables.

---

### Onshape Browser Extension

**Status:** Currently blocked pending Onshape support resolution

The browser extension would allow right-clicking parts in Onshape and selecting "Export to PenguinCAM". Configuration exists but visibility issues are being resolved with Onshape support.

#### Current Configuration (for reference)

In Onshape Developer Portal → OAuth app → **Extensions** tab:

**Extension Name:** `Export to PenguinCAM`

**Location:** `Element tab` (recommended)
- Shows in the ☰ menu when viewing a Part Studio

**Alternatives if Element tab doesn't work:**
- Element context menu (right-click Part Studio in tree)
- Document list context menu (right-click document)

**Context:** `Inside document`

**Action URL:**
```
https://penguincam.popcornpenguins.com/onshape/import
```

**Action Type:** `GET`

**Icon:** Upload your team logo (SVG format, max 100KB)

#### Workaround (While Extension is Unavailable)

**Users can still process Onshape parts via direct URL:**

1. Open Part Studio in Onshape
2. Copy the URL from browser address bar
   - Example: `https://cad.onshape.com/documents/abc123.../w/xyz789.../e/def456...`
3. In PenguinCAM, there will be an "Import from Onshape" option
4. Paste the URL
5. PenguinCAM extracts document/workspace/element IDs automatically

---

### Testing Onshape Import

#### Step 1: Authenticate with Onshape

1. Visit PenguinCAM: `https://penguincam.popcornpenguins.com`
2. You should see "Connect to Onshape" button or link
3. Click it
4. Onshape authorization page appears
5. Review permissions:
   - Read your documents
   - Read user information
6. Click **"Allow"**
7. Redirected back to PenguinCAM

#### Step 2: Import a Test Part

**Using Direct API (Workaround):**

1. Create a simple test part in Onshape
   - Rectangle with a couple holes
   - Make sure it's a flat plate
2. Copy the Part Studio URL
3. In PenguinCAM, use import feature with URL
4. PenguinCAM should:
   - Auto-detect the top face
   - Export DXF
   - Generate G-code preview

**Expected Result:**
- DXF exported successfully
- G-code generated
- 3D preview shows toolpaths

---

## Troubleshooting

### Onshape Issues

#### OAuth Authorization Fails

**Problem:** Can't authorize Onshape or get error during OAuth

**Solutions:**
1. Verify redirect URLs in Onshape app settings match exactly:
   ```
   https://penguincam.yourdomain.com/onshape/oauth/callback
   ```
2. Check `ONSHAPE_CLIENT_ID` and `ONSHAPE_CLIENT_SECRET` in Railway
3. Ensure `BASE_URL` matches your domain exactly
4. Try logging out of Onshape, clearing cookies, and trying again

---

#### "Failed to Export DXF"

**Problem:** Onshape connection works but DXF export fails

**Possible Causes:**
1. Part Studio has no faces to export
2. User lacks permissions to document
3. Document is in a shared workspace without access
4. Onshape API endpoint changed

**Solutions:**
1. Verify Part Studio has actual geometry
2. Check user has "View" or "Edit" access to document
3. Try with a document you own
4. Check PenguinCAM logs in Railway for specific error

---

#### Can't Find Top Face

**Problem:** "No horizontal faces found"

**Causes:**
- Part is not a flat plate
- Face normal isn't pointing up/down
- Part geometry is complex

**Solutions:**
1. Verify part has a flat top face
2. Check face is perpendicular to Z-axis
3. For complex parts, may need manual face selection (future feature)

#### Onshape Document Access

**Problem:** Can't import from Onshape document

**Causes:**
- Document is private
- User not in share list
- Wrong Onshape account

**Solutions:**
1. Share document with user's Onshape account
2. Verify user logged into correct Onshape account
3. Try with a public document first (test)

---

## Integration Workflow

### Complete User Flow

Here's how everything works together:

1. **Student authorizes Onshape (first time)**
   - Click "Connect to Onshape"
   - Authorize read access

2. **Student designs part in Onshape**
   - Creates flat plate in Part Studio
   - Adds holes, pockets, perimeter

3. **Student exports to PenguinCAM**
   - Copies Part Studio URL
   - Pastes into PenguinCAM import
   - OR uses browser extension (when available)

4. **PenguinCAM processes part**
   - Auto-detects top face
   - Exports DXF from Onshape
   - Generates G-code
   - Shows 3D preview

5. **Student reviews and downloads**
   - Checks toolpaths in 3D view
   - Downloads G-code locally

6. **Manufacturing**
   - Opens the downloaded G-code file
   - Loads into CNC machine
   - Manufactures part!

---

## Best Practices

### Onshape Organization

**Folder structure:**
```
Team Documents/
└── FRC 2026 Season/
    └── Robot Parts/
        ├── Chassis Plates/
        ├── Gearbox Mounts/
        └── Intake Components/
```

**Naming convention:**
- `SUBSYSTEM_PartName_v1`
- Example: `CHASSIS_BaseFrame_v2`

---

### G-code Filenames

**File naming:**
- Auto-generated by PenguinCAM
- Format: `{dxf_name}_{timestamp}.nc`
- Keeps versions separate

---

### Access Control

**Onshape Sharing:**
- Share design folders with whole team
- Use Onshape Teams for organization

---

## Testing Checklist

Before going live with students:

**Onshape:**
- [ ] OAuth app created
- [ ] Client ID/Secret in Railway
- [ ] Test authorization with mentor account
- [ ] Test import with sample part
- [ ] Verify top face detection works
- [ ] Check DXF export quality

**Integration:**
- [ ] End-to-end: Onshape import, G-code generation, and local download
- [ ] Test with student account
- [ ] Verify on mobile (responsive)
- [ ] Check error messages are helpful

---

## Next Steps

Once integrations are working:

1. ✅ Train students → [quick-reference-card.md](quick-reference-card.md)
2. ✅ Monitor usage during build season
3. ✅ Plan improvements → [../ROADMAP.md](../ROADMAP.md)

---

## Quick Reference

**Onshape OAuth App:**
- Developer Portal: Profile → Preferences → API & Developer Settings
- Redirect URL: `https://your-domain.com/onshape/oauth/callback`
- Permissions: Read documents, Read user info

**Environment Variables:**
```bash
ONSHAPE_CLIENT_ID=xxxxx
ONSHAPE_CLIENT_SECRET=xxxxx
```
---

**Last Updated:** January 2026
**Maintained by:** FRC Team 6238 Popcorn Penguins
