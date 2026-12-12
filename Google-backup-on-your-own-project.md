# cloudgoogle with your own Google Cloud project

*zpaqfranz 66.4a and later. This is what you see today (2026-12-12) on a Windows PC in Italy, with Chrome set to English. Google changes its console often: some details will be different for you, and sooner or later they surely will be.*

## Do you need it?

Most people do not.
With the client built into zpaqfranz the backups already go to **your** Google Drive, into your space, and nobody else sees them.
What belongs to me is only the *identity of the program* at Google (my project "zpaqfranz").

Still, openness, transparency and independence are sacred to me. So from 66.4 nothing stops you from cutting loose from my project completely and making one of your own.
It takes a series of steps in the Google console: none of them is hard, but there are many of them.
You will click here and there, fill in several fields and, at the end, download a configuration file (a JSON) prepared by Google.
Is it worth it?
You decide: as I see things, you are the one who must be in control of everything.

With your own project the identity is yours too: the Google page shows **your** app name, the use of the API is counted on your project, and nothing depends on my project.
A company with Google Workspace may allow only its own apps ("Internal").

What changes for you afterwards: nothing in your command lines.
The backups go to a different folder, **My Drive/myzpaqfranz** (see the end of this page).

Why a different name, and not just `zpaqfranz`? Google Drive allows two folders with the same name, and your project cannot see the folders made by mine (nor mine yours, see below).
With the same name you would end up with two `zpaqfranz` folders, impossible to tell apart.
This way, if you see `myzpaqfranz`, the backups were made with **your** project, and everything is as it should be.
I hope the reason is clear.

Time needed: about 15 minutes, once. You need a Google account and a browser.
Paying is not needed: the Drive API is free, and Google does not ask for a credit card.

If you have never been there: the Google Cloud console is (simplifying) the area for programmers, where external programs are connected to the services of Google.
Being made for developers it is not very friendly and, above all, it changes often, with every update and new release.
So go by feel: follow the logic of each step, rather than every single click.

---

## 1. A new project

Open **https://console.cloud.google.com/projectcreate**, signed in with the Google account whose Drive will receive the backups (the first time, Google asks you to accept its terms). Give the project a name, say `My backup`, and press **Create**.

![New project](https://github.com/user-attachments/assets/20c5465b-a664-4769-8fb9-bfe53f048bb8)
## 2. Turn on the Google Drive API

Open **https://console.cloud.google.com/apis/library/drive.googleapis.com** (check at the top that your new project is selected) and press **Enable**.

![Enable the Drive API](https://github.com/user-attachments/assets/4c2838ea-c5cf-4245-bd26-c93f93218f7c)

The page that follows says **Status: Enabled**.

![Drive API enabled](https://github.com/user-attachments/assets/b08f6596-6126-48bc-8af2-789cb5a6db48)

## 3. The name of your app (Google Auth Platform)

Open **https://console.cloud.google.com/auth/overview** and press **Get started**. Four short steps:

1. **App Information**: the app name (Google shows it when you authorize, say `My backup`) and your e-mail as user support e-mail. **Next**.

   ![App information](https://github.com/user-attachments/assets/40613784-4c02-454d-8aab-50cc24bbaa00)

2. **Audience**: **External** (an ordinary Gmail account). With Google Workspace, if only people of your company will use it: **Internal**. **Next**.

   ![Audience](https://github.com/user-attachments/assets/0e01928c-b2a8-44ed-a426-b096fcee2ed4)

3. **Contact Information**: your e-mail again. **Next**.

   ![Contact](https://github.com/user-attachments/assets/267d7e49-8fe1-4241-a625-6ad932444168)

4. **Finish**: tick *I agree to the Google API Services: User Data Policy*, **Continue**, then **Create**.

   ![Finish](https://github.com/user-attachments/assets/77671051-c8af-4de1-87b6-e75772dff348)

## 4. The permission: drive.file, nothing else

This step matters a lot, and it is worth stressing.
Here you decide **what** the new app may do. With broad rights it could, say, read your e-mail or your calendar, and that is bad.
You want it to touch only files on the Drive (that much it needs, or it could not upload anything), and not even all of them.

Open **https://console.cloud.google.com/auth/scopes**, press **Add or remove scopes**, type `drive.file` in the filter, tick the line *Google Drive API .../auth/drive.file*, press **Update**.

![The drive.file scope](https://github.com/user-attachments/assets/588e24ed-906b-4f13-8925-6eb2d49def68)

The scope is now among **Your non-sensitive scopes**. Scroll down and press **Save**.

![Scope saved](https://github.com/user-attachments/assets/4098ab9e-1813-40bd-8dd7-6b43586a9ba8)

`drive.file` lets zpaqfranz see only the files it makes itself: not the rest of your Drive.
Instead of a free hand on the whole Drive, the access is limited to what zpaqfranz uploaded.
In short: the **minimum** rights needed, nothing more.

## 5. Two links and a domain (Branding)

Since the autumn of 2026 the console does not let you publish the app (next step) until the Branding page has an **Application home page**, an **Application privacy policy link** and an **Authorized domain**. The page does not say so: the **Publish app** button just stays grey.

Probably a defect (!) of the console, or rather a behaviour written in some obscure README that nobody has read.
Anyway, what matters is to know it.
Between you and me: this privacy policy is one you write for yourself. It is **your** project, nobody else will authorize it, so there is nobody to inform: you would be telling yourself what you do with your own data.
So I suggest values that point to the zpaqfranz repository on GitHub, easy to check.

Open **https://console.cloud.google.com/auth/branding** and fill in:

- Application home page: `https://github.com/fcorbelli/zpaqfranz`
- Application privacy policy link: `https://github.com/fcorbelli/zpaqfranz/blob/main/PRIVACY.md`
- Authorized domains, **Add domain**: `github.com`

then **Save**. (Any page of yours works as well, with its domain.) **Do not upload a logo**: with a logo Google wants a verification of the app, which takes days.

![Branding links](https://github.com/user-attachments/assets/4bef2242-809d-4511-924f-ca075c81804e)

## 6. Publish the app: do not skip it

This is another key point.
Simplifying, an app has two states.
In **Testing** Google checks less, but the app is only for trying things out, with limits that a backup cannot live with (see below).
**In production** is the normal state, where the program works for real, without shortcuts (forgive the wording).
You want your project in production.

Open **https://console.cloud.google.com/auth/audience**, press **Publish app**, then **Confirm**.

![Publish](https://github.com/user-attachments/assets/1f4d7eba-21e9-4365-b1ac-b1dcebd0c79b)

The status becomes **In production**.

![In production](https://github.com/user-attachments/assets/a5bb7ba7-47a9-4fcf-9869-df35609d54bd)

**Why it matters.** An app left in *Testing* works, but Google refuses its tokens after **7 days**: the first backup goes well, the one a week later fails. Publish it **before** you authorize zpaqfranz. With only `drive.file`, no logo and fewer than 10 domains no verification is needed (the dialog says so), and Google shows no "unverified app" warning. Internal apps (Workspace) have no Testing at all.

## 7. The client: download its JSON at once

Now Google makes a file (let us call it the key) in JSON format, that is, plain text.
It is the identity of **your** app: what zpaqfranz shows Google to say "I am My backup".
By itself it does not open your Drive: that is the job of the token, made in step 8 when you say yes in the browser.

zpaqfranz carries **mine** inside. The values are "hidden", so to speak, with a plain XOR, the same trick as ahahencrypt: not a protection, only so that GitHub does not get angry when it finds them in the source. The widely used rclone does the same.
By the way, inside zpaqfranz there are **two** of them, two "branches": the second one lets you authorize also from machines without a browser (a NAS).
With your own project I did not want to complicate things further: zpaqfranz uses only a Desktop app client. For a NAS there is a simpler way, see *Good to know*.

Keep this JSON file: it makes a new token without going back to the console (see *Token and JSON* below).

Open **https://console.cloud.google.com/auth/clients/create**. Application type: **Desktop app**. Name: whatever you like (only you see it), say `zpaqfranz`. Press **Create**.

![Desktop app](https://github.com/user-attachments/assets/c0cb9b8b-323a-4e2c-b396-9689efad57fb)

In the window that opens press **Download JSON** **before** pressing OK: **once this window is closed, Google never shows the secret again**. You get a file named like `client_secret_123456789012-abc...apps.googleusercontent.com.json`: keep it in a folder of yours, not among the data of the backup.

![Download JSON](https://github.com/user-attachments/assets/3a395b3c-a566-49f3-a6a1-1e9cce184787)

## 8. zpaqfranz: authorize once

We are nearly there: give zpaqfranz (66.4a or later, of course) the JSON file, and it will use **your** client instead of **mine**.
Remember, this is essential: the choice is made when the token is made. Without `-googleclient` at that moment the token is of **my** client, as always.
Relax, though: as a further check, the backups made with **your** client go to the Drive folder `myzpaqfranz`, the ones made with **mine** to `zpaqfranz`.
In short, a quick double check that everything went well.

On the computer that will make the backups, as the user that will run them:

```
zpaqfranz work google -googleclient c:\cred\client_secret_123456789012-abc.apps.googleusercontent.com.json
```

The browser opens on the Google page, with the name of **your** app. Choose the account:

![Choose the account](https://github.com/user-attachments/assets/d1f878c6-5147-40c0-879c-e79ed9e18ec8)

then **Continue**:

![Continue](https://github.com/user-attachments/assets/f2db1efa-3986-43ae-a872-34938f79ad4f)

The page says `zpaqfranz: authorized. You can close this page`.

![Authorized](https://github.com/user-attachments/assets/9ca492ec-51cc-4316-80dd-a04badb6a269)

In the terminal:

```
The token of Google is in C:/Users/you/AppData/Roaming/zpaqfranz/google.token (who has it opens the files of zpaqfranz on that Drive)
Google Drive of you@gmail.com (project my-backup-123456): 14.98 GB free of 15.00 GB
No backup on Google Drive
```

`(project ...)` tells you that your client is in use. The token remembers it: from now on the backups need neither the JSON nor `-googleclient`.

If you already had a token of the built-in client in the same place, zpaqfranz stops (`46678`) and changes nothing: rename the old file first (keep it if you still want to reach the old backups: `-googletoken google_old.token`).

### Token and JSON: what to keep

zpaqfranz uploads with the **token**, a file on your disk (a kind of "password for Google"): the one named in the terminal above, or the one you give with `-googletoken`.
On another computer, after a reinstall, or if you delete it, it is not there.

- **Keep the token.** It is "the password" to upload your backups (and to read them back). As long as you have it, the JSON is not needed for anything: you could even delete it.
- **Keep the JSON too**, somewhere safe, not with the backups. If you lose the token, the next run with `-googleclient file.json` makes a new one, with a new authorization in the browser.
  Nobody stops you from deleting the token by hand on purpose, say to switch between my project and yours (simpler: two token files, picked with `-googletoken`).
  Careful: with no token and no `-googleclient`, zpaqfranz authorizes with **my** client. A scheduled `cloudgoogle` does not get yours back by itself.
- **Lost both?** Nothing catastrophic. Your backups stay on your Drive, and you can download them from the browser at any time.
  To get the automation back: in the same project, a new Desktop app client (step 7), its JSON, then step 8.
  With a **new** project instead you would get a **second** `myzpaqfranz` folder: a new project does not see the files of the old one, for the reason explained at the top.

Short version: keep the token. The JSON only serves to make the token again. Without both, you start again from step 7: a nuisance, not a disaster.

## 9. The backups: as always

```
zpaqfranz cloudgoogle c:\backup\docs.zpaq c:\users\you\documents -key alongpassword
```

The same line as with the built-in client. The first run of a backup that already has parts here asks you to type your e-mail before uploading everything (the new project sees nothing of the old backups, see below); a scheduled task cannot answer, so run the first one by hand.

In the Drive the backups of your project are in **myzpaqfranz**, the ones of the built-in client stay in **zpaqfranz**:

![Two folders](https://github.com/user-attachments/assets/57c11e25-9c34-4e69-8418-640063ba8e18)

(The Drive is shown in the language of the account. Aka: ITALIAN 😄 )

---

## Good to know

- **Two folders, two worlds.** With `drive.file` a project sees only the files it made. Your project does not see the backups of `zpaqfranz`, and the built-in client does not see the ones in `myzpaqfranz`. Nothing is lost: both stay on your Drive, downloadable from the browser at any time.
- **Token and JSON.** I say it again: with the token, the JSON is not needed. Lose the token, and the JSON makes it again. Lose both, and you start again (see above). Treat the token as a key: whoever has it can read and delete your backups, not the rest of the Drive. BTW zpaqfranz does NOT delete anything, by design, on Google Drive. But someone else, with the token, can.
- **No `-device`, no ssh.** A Desktop app client authorizes in the browser of the computer where zpaqfranz runs (`46677`). For a computer without a browser: authorize on a PC, then copy the token file there. This is the case of a NAS: rather than a complicated procedure (it can be done, and **my** project does it), just put there the token made on a PC, and that's it.
- **Unused clients are deleted.** Google deletes OAuth clients unused for 6 months. A backup that runs regularly keeps the client alive. This does not depend on me: it is a rule of Google.
- **A new secret** (Clients, your client, **Add secret**): give zpaqfranz a JSON with the new secret once (`-googleclient`, same client id): the token is updated. Only then disable the old secret.
- **Taking the access away**: https://myaccount.google.com/connections, your app, delete the connection. Deleting the project, or its client, stops every token of it. From then on you reach (download) your backups only from the Drive in the browser.

## If something goes wrong

| What you see | What to do |
|---|---|
| **Publish app** is grey | step 5: home page, privacy policy link, authorized domain, Save |
| Google: "Access blocked ... has not completed the Google verification process" | the app is still in Testing: step 6 |
| `46558` about a week after the first backup | the app was left in Testing: step 6, then authorize again |
| `46559 ... Google Drive API has not been used in project ...` | step 2 |
| Google: `redirect_uri_mismatch` or `invalid_client` in the browser | the JSON is not of a **Desktop app** client: step 7 |
| `46671` / `46672` / `46673` | the JSON cannot be read / is not the downloaded file / is not a Desktop app client |
| `46674` | the client was deleted, or its secret disabled: a new JSON (same client: the token is updated; another client: a new token) |
| `46678` | there is already a token of another client: rename it |
| `46679` | the token of your client is damaged: `-googleclient` with its JSON, to authorize again |
