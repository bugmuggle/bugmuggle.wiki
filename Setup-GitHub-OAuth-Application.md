## Setup GitHub OAuth App

1. Login into your GitHub account.
2. Click on your profile and open **Settings** page
<img width="749" alt="Screenshot 2025-02-28 at 10 04 13 PM" src="https://github.com/user-attachments/assets/c1daa1b3-6c90-4904-89d5-4459030948ec" />

3. Scroll down settings page and open **Developer settings** section
![image](https://github.com/user-attachments/assets/99d976f7-75dc-4c98-b4a8-a25672234759)

4. Click on **OAuth Apps** and click on **New OAuth App**
<img width="1170" alt="image" src="https://github.com/user-attachments/assets/2761603b-9cc7-4007-b4f5-40b7556fdfae" />

5. Register a new OAuth app with following details:
    * Application name - <Your app name>
    * Homepage URL - <Your app URL htts://your-app.xyz>
    * Authorization callback URL - `<your-app-host>/auth/github`

> If your app is for development, you should include "Authorization callback URL" as `http://localhost:3000/auth/github`.
> Create two different OAuth apps, one for development with `http://localhost:3000` and one for production `https://<your-host>`