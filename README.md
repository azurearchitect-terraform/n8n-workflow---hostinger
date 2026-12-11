# n8n Instagram AI Studio (Hostinger Ready)

Automated multi-account Instagram content studio built on **n8n**, **Google Gemini**, **Google Sheets**, **ImgBB / Cloudinary**, and the **Meta Instagram Graph API**.

## Workflows Included

1. **`workflows/instagram-studio-workflow.json` (Recommended — Full Web Studio + Multi-Account + Scheduling + Reels)**
   - **Built-in Password-Protected Web Dashboard** (`/webhook/ig-studio`) with multi-user login gate.
   - **Multi-Account Management** via an `Accounts` tab in Google Sheets (each account has its own IG Business ID, token, niche, tone, and static contact/DM footer).
   - **Per-Post Scheduling (`Scheduled_At`)** from the Web UI or Google Sheets (1-minute watcher checks due posts automatically).
   - **Photo Posts (`IMAGE`) & Video Reels (`REELS`)** with Meta container status polling loop.
   - **Custom Message & Custom Image/Video Support:** skips AI text/image whenever you supply your own.
   - **Real-Time Google Search Trends + Gemini `googleSearch` Grounding** for save-worthy hooks and 3-tier SEO hashtags.
   - **Table View + Card View**, thumbnails, Created / Approved / Posted / Scheduled timestamps, bulk **Select All + Approve One-by-One**, and single/bulk row deletion.

2. **`workflows/instagram-gemini-workflow.json`** — Direct Gemini + Google Sheets approval workflow (no Web UI).
3. **`workflows/instagram-omniroute-workflow.json`** — OmniRoute local AI gateway + Google Sheets approval workflow.

---

## Hostinger n8n Setup

### 1. Environment Variables (Hostinger Docker / VPS)
```env
WEBHOOK_URL=https://n8n.yourdomain.com/
GENERIC_TIMEZONE=Asia/Kolkata
TZ=Asia/Kolkata
```

### 2. Google Cloud & Google Sheets Setup
1. Enable **Google Sheets API** and **Google Drive API** in [Google Cloud Console](https://console.cloud.google.com/).
2. Create an **OAuth 2.0 Web Client** and add Authorized Redirect URI:
   `https://n8n.yourdomain.com/rest/oauth2-credential/callback`
3. Create a Google Sheet with **3 tabs**:
   - **`Sheet1`** headers (Row 1):
     `Topic | Image_URL | Image_Prompt | Caption | Status | IG_Post_ID | Notes | Custom_Message | Account | Created_At | Approved_At | Posted_At | Scheduled_At | Media_Type | Video_URL`
   - **`Accounts`** headers (Row 1):
     `Account_Name | IG_Business_Account_ID | IG_Access_Token | Brand_Niche | Brand_Tone | Static_Footer | Active`
   - **`Settings`** headers (Row 1):
     `key | value`

### 3. Configure & Activate in n8n
1. Create your **Google Sheets OAuth2 API** credential in n8n.
2. Import `workflows/instagram-studio-workflow.json`.
3. Update your **Spreadsheet ID** and **Google Sheets credential** on the Google Sheets nodes.
4. Set your keys & login credentials in:
   - **`Workflow Config`**: `gemini_api_key`, `imgbb_api_key`, optional `cloudinary_cloud_name` & `cloudinary_upload_preset` (for direct MP4 Reel uploads), `ig_business_account_id`, `ig_access_token`.
   - **`API Config`** & **`Run Auth Config`**: set identical `studio_users` (e.g. `admin:StrongPass1,editor:StrongPass2`) and `studio_secret`.
5. **Publish / Activate** the workflow and open:
   `https://n8n.yourdomain.com/webhook/ig-studio`
