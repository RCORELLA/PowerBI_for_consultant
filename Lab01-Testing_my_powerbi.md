# Power BI AppSource App Modification Guide

A comprehensive guide to download, modify, and republish Power BI apps from AppSource.

## Table of Contents
- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Phase 1: Download the AppSource App](#phase-1-download-the-appsource-app)
- [Phase 2: Download the PBIX File](#phase-2-download-the-pbix-file)
- [Phase 3: Modify in Power BI Desktop](#phase-3-modify-in-power-bi-desktop)
- [Phase 4: Republish to Your Workspace](#phase-4-republish-to-your-workspace)
- [Phase 5: Create and Publish Your Demo App](#phase-5-create-and-publish-your-demo-app)
- [Phase 6: Verify the Publication](#phase-6-verify-the-publication)
- [Troubleshooting](#troubleshooting)
- [Best Practices](#best-practices)

## Overview

This guide walks you through the process of:
1. Installing a Power BI app from AppSource
2. Downloading the PBIX file
3. Modifying it in Power BI Desktop
4. Publishing to a new workspace
5. Creating your own app
6. Verifying the publication

## Prerequisites

- **Power BI Pro or Premium Per User (PPU) license**
- **Power BI Desktop** installed on your computer
- **Workspace admin permissions** in the target workspace
- **Access to Power BI Service** (app.powerbi.com)

## Phase 1: Download the AppSource App

### Step 1.1: Access AppSource
```
1. Navigate to https://appsource.microsoft.com
2. Click on "Apps" in the top menu
3. Select "Power BI apps" from the filter
```

### Step 1.2: Find and Install the App
1. Search for your desired app using the search bar
2. Click on the app to view details
3. Click **"Get it now"**
4. Sign in with your Power BI credentials if prompted
5. Select the workspace where you want to install the app
6. Configure any required parameters (data sources, refresh settings)
7. Click **"Install"** and wait for completion

### Step 1.3: Verify Installation
1. Go to Power BI Service (app.powerbi.com)
2. Navigate to the workspace where you installed the app
3. Verify that datasets, reports, and dashboards are present

## Phase 2: Download the PBIX File

> ⚠️ **Important**: Not all AppSource apps allow PBIX downloads. This depends on the publisher's settings.

### Method 1: Direct Download (If Available)
1. Open Power BI Service (app.powerbi.com)
2. Navigate to your workspace
3. Find the report you want to modify
4. Click the **ellipsis (…)** next to the report name
5. Select **"Download this file"**
6. Choose one of the following options:
   - **"A copy with a live connection"** - Keeps connection to the published dataset
   - **"A copy with updates from me"** - Includes the data model

### Method 2: If Download is Disabled
If the download option is grayed out or unavailable:
- The publisher has restricted downloads
- You'll need to create a new report connected to the dataset
- Or recreate the report from scratch

### Method 3: Save As (Alternative)
1. Open the report in Power BI Service
2. Click **"File"** → **"Save a copy"**
3. This creates a copy you can then download

## Phase 3: Modify in Power BI Desktop

### Step 3.1: Open the PBIX File
1. Launch **Power BI Desktop**
2. Click **"File"** → **"Open"**
3. Navigate to your downloaded PBIX file
4. Open the file

### Step 3.2: Make Your Modifications

**Visual Modifications:**
- Add/remove visuals
- Change chart types
- Modify colors and themes
- Update layouts and page designs
- Add new report pages

**Data Model Changes:**
```
- Create new measures
- Add calculated columns
- Modify relationships
- Update data types
- Create new tables (via DAX or Power Query)
```

**Data Source Updates:**
1. Go to **"Transform data"** → **"Data source settings"**
2. Update connection strings if needed
3. Refresh credentials
4. Test data refresh

### Step 3.3: Test Your Changes
- Verify all visuals render correctly
- Test filters and slicers
- Validate calculations and measures
- Check cross-filtering behavior
- Test data refresh (if applicable)

### Step 3.4: Save Your Work
1. Click **"File"** → **"Save"** or **"Save As"**
2. Choose a descriptive file name
3. Save to a secure location

## Phase 4: Republish to Your Workspace

### Step 4.1: Choose Target Workspace
1. In Power BI Desktop, click **"File"** → **"Publish"**
2. Sign in if prompted
3. Select your target workspace from the list
   - **Important**: You need Admin, Member, or Contributor rights
4. Click **"Select"**

### Step 4.2: Handle Publishing Options
- If a dataset/report with the same name exists, you'll be asked to replace it
- Choose **"Replace"** to overwrite or **"Cancel"** to rename first

### Step 4.3: Monitor Publishing Progress
- Wait for the "Publishing to Power BI" dialog to complete
- Click **"Open [Report Name] in Power BI"** when finished

### Step 4.4: Verify in Power BI Service
1. Navigate to your workspace in Power BI Service
2. Confirm the report appears in the reports list
3. Confirm the dataset appears in the datasets list
4. Open the report to ensure it displays correctly

## Phase 5: Create and Publish Your Demo App

### Step 5.1: Prepare Your Workspace Content
1. Go to your workspace in Power BI Service
2. Ensure all reports and dashboards are finalized
3. Remove any test or unwanted content
4. Organize content logically

### Step 5.2: Create the App
1. In your workspace, click **"Create app"** (top-right corner)
2. This opens the app setup wizard

### Step 5.3: Configure Setup Tab
**App Details:**
- **App name**: Enter a descriptive name for your demo app
- **Description**: Add a clear description of what the app does
- **App logo**: Upload a logo (optional but recommended)
- **App theme color**: Choose a brand color

**Support Information:**
- **Support site**: Add a URL for help documentation
- **Contact**: Add support email or contact information

### Step 5.4: Configure Navigation Tab
1. Click on **"Navigation"** tab
2. **Build navigation:**
   - Drag and drop reports/dashboards into the navigation pane
   - Create sections to organize content
   - Reorder items as needed
   - Hide items you don't want visible

3. **Set landing page:**
   - Choose which report/dashboard appears first when users open the app

### Step 5.5: Configure Permissions Tab
1. Click on **"Permissions"** tab
2. **Add users/groups:**
   - Click **"Add people or groups"**
   - Enter email addresses or Azure AD group names
   - Assign appropriate permissions

3. **Permission options:**
   - **Build permission**: Allows users to build reports on underlying datasets
   - **Reshare permission**: Allows users to share the app with others
   - **Install app automatically**: Auto-installs for specified users

4. **Manage data permissions:**
   - Configure Row-Level Security (RLS) if needed
   - Set dataset permissions separately if required

### Step 5.6: Publish the App
1. Review all settings
2. Click **"Publish app"** (top-right corner)
3. Confirm the publication
4. Wait for the success message
5. Copy the app link to share with users

### Step 5.7: Update App (For Future Changes)
When you need to update the app:
1. Make changes to reports/dashboards in the workspace
2. Click **"Update app"** in the workspace
3. Modify any app settings if needed
4. Click **"Update app"** to republish

## Phase 6: Verify the Publication

### Step 6.1: Test as a Publisher
1. Click the app link or find it in **"Apps"** section
2. Open the app and verify:
   - Landing page loads correctly
   - Navigation menu is properly structured
   - All reports and dashboards are accessible
   - Visuals render correctly
   - Filters and interactions work as expected

### Step 6.2: Test Data Refresh
1. Go back to the workspace
2. Navigate to the dataset
3. Click **ellipsis (…)** → **"Refresh now"**
4. Monitor refresh status
5. Verify updated data appears in the app

### Step 6.3: Test as an End User
1. **Share with a test user** (if possible)
2. Have them open the app using the shared link
3. Verify their experience:
   - Can they access the app?
   - Do permissions work correctly?
   - Can they see only what they should see?
   - Do RLS rules apply correctly (if configured)?

### Step 6.4: Check App Settings
1. In the workspace, click **"…"** → **"Manage app"**
2. Review all three tabs:
   - **Setup**: Verify name, description, logo
   - **Navigation**: Check structure and landing page
   - **Permissions**: Confirm user access is correct

### Step 6.5: Monitor Usage (Optional)
1. Go to workspace settings
2. Check **"Usage metrics"** for the app
3. Monitor:
   - Number of users accessing the app
   - Most viewed reports
   - User engagement patterns

### Step 6.6: Verification Checklist
- [ ] App appears in the Apps section
- [ ] App link works correctly
- [ ] Landing page displays properly
- [ ] Navigation is correct and complete
- [ ] All reports open without errors
- [ ] Visuals load and display data
- [ ] Filters and slicers work correctly
- [ ] Cross-filtering behaves as expected
- [ ] Permissions are correctly applied
- [ ] RLS rules work (if applicable)
- [ ] Data refresh completes successfully
- [ ] Mobile layout works (if configured)
- [ ] Test users can access the app
- [ ] Branding (logo, colors) is correct

## Troubleshooting

### Issue: Cannot Download PBIX
**Solution:**
- The publisher may have disabled downloads
- Create a new report connected to the published dataset
- Contact the app publisher for access

### Issue: Publishing Fails
**Solutions:**
- Check your workspace permissions (need Admin/Member/Contributor)
- Verify you have a Power BI Pro or PPU license
- Check data source credentials
- Ensure dataset size is within limits (1 GB for Pro)

### Issue: Data Refresh Fails
**Solutions:**
- Check data source credentials in dataset settings
- Verify gateway connection (for on-premises data)
- Review refresh history for specific error messages
- Update data source connections if they've changed

### Issue: App Users Can't Access Content
**Solutions:**
- Verify users have been added to app permissions
- Check if users have appropriate licenses
- Verify RLS configuration isn't blocking access
- Ensure app has been published (not just saved as draft)

### Issue: Visuals Don't Display in App
**Solutions:**
- Clear browser cache
- Check if custom visuals are enabled in tenant settings
- Verify data source connections are active
- Test in different browsers

## Best Practices

### Development
- ✅ Always save a backup copy before making major changes
- ✅ Test thoroughly in Power BI Desktop before publishing
- ✅ Use descriptive names for measures and calculated columns
- ✅ Document your DAX formulas with comments
- ✅ Optimize data model for performance

### Publishing
- ✅ Use separate workspaces for Development, Test, and Production
- ✅ Version control your PBIX files (use Git or OneDrive)
- ✅ Schedule data refreshes during off-peak hours
- ✅ Configure incremental refresh for large datasets
- ✅ Set up data refresh failure alerts

### App Management
- ✅ Keep app descriptions clear and up-to-date
- ✅ Use logical navigation structure
- ✅ Set appropriate landing pages
- ✅ Review permissions regularly
- ✅ Communicate updates to users
- ✅ Monitor usage metrics to understand user behavior

### Security
- ✅ Implement Row-Level Security (RLS) when needed
- ✅ Follow principle of least privilege for permissions
- ✅ Use Azure AD groups instead of individual users
- ✅ Regularly audit app access
- ✅ Protect sensitive data with encryption

### Documentation
- ✅ Document data sources and refresh schedules
- ✅ Create user guides for complex features
- ✅ Maintain a change log for app updates
- ✅ Document RLS rules and permissions structure
- ✅ Keep contact information current

---

## Additional Resources

- [Power BI Documentation](https://docs.microsoft.com/power-bi/)
- [Power BI Community](https://community.powerbi.com/)
- [Power BI Blog](https://powerbi.microsoft.com/blog/)
- [AppSource Marketplace](https://appsource.microsoft.com)

---

**Last Updated**: November 2025  
**Version**: 1.0

**Contributing**: Feel free to submit issues or pull requests to improve this guide.
