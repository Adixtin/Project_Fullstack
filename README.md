# REACT + VITE web application

This is a web app that lets you make a strong memorable password, test your passphrase and educate yourself on this topic.
You can see it here [pass-forge](https://password-generator-omega-flax-49.vercel.app) and check your cybersecurity posture when it comes to the password side.

Application uses CeWL for generating a password list based on the information provided about the user provided by them. It lets them see how similar or identical the password are and change it in case. App also uses recaptcha to avoid bots using this feature for e.g. attacks.

The app lets you read blogs about the password rules, why are they important and what to use cause password itself isnt enough.

Other feature of it is to help users create their password thats easy to remeber with thing they've learnt in the blogs. 
Additionally they can set some rules of how the password would look such as:
- Uppercase and lowercase letters
- Numbers
- Symboles
- Amount of words
- Length

Also the website suggest for the user to visit the [HaveIBeenPwend](https://haveibeenpwned.com/) site to checkout if their password got leaked amongst many data leaks

## Screenshots
<img width="2504" height="1289" alt="image" src="https://github.com/user-attachments/assets/b70d2fe4-8dce-48dc-8794-08316c5ebd75" />
<img width="2504" height="1292" alt="image" src="https://github.com/user-attachments/assets/23758e10-1a4d-4bd5-9a30-a14b6225cab4" />
<img width="2504" height="1293" alt="image" src="https://github.com/user-attachments/assets/7a7077a1-b383-40fc-bc46-1b78e22bc034" />
<img width="2500" height="1295" alt="image" src="https://github.com/user-attachments/assets/9db55f8c-254e-459d-b497-ed83464570a5" />

## Tech stack
- React
- Vite
- Typescript
- Tailwind
- react query, zod

## Installation
```cmd
git clone https://github.com/Adixtin/pass_forge.git
cd pass_forge
npm i
npm run dev
```

## Security Notes

- No passwords are stored by the application.
- Password analysis happens locally in the browser.
- The only external request is Google reCAPTCHA used to prevent automated abuse.
- The application encourages users to check breach exposure via Have I Been Pwned.

