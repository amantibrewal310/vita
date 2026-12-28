# Vita
A on demand Video Streaming platform.
Live: https://vita-stream.herokuapp.com/

## Launch video

[![Vita launch video poster](docs/launch.jpg)](https://github.com/amantibrewal310/vita/releases/download/launch-video/vita-launch.mp4)

[A 25-second trailer that hits its own paywall.](https://github.com/amantibrewal310/vita/releases/download/launch-video/vita-launch.mp4)
The screens are recreated from this repo's code with placeholder data. Music is "Happy Beats /
Business Moves Vol. 12" by Sascha Ende ([ende.app](https://ende.app/en)), CC BY 4.0.

## How to run?
* Clone the Repository.
* Make a virtual environment.
* Change directory to `vit-django/` to navigate to the backend directory.
* Run `pip install -r requirements.txt` to install the dependencies.
* Create `.env` file set following variables - 
  `SECRET_KEY, DEBUG, FB_SOCIAL_AUTH_KEY, FB_SOCIAL_SECRET, AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, AWS_STORAGE_BUCKET_NAME, BRAINTREE_MERCHANT_ID, BRAINTREE_PUBLIC_KEY, BRAINTREE_PRIVATE_KEY, EMAIL_HOST_USER, EMAIL_HOST_PASSWORD` to able to access all the features like FB login, AWS S3 Bucket, Braintree Payment Gateway and Send Mail.
* Run `python manage.py makemigrations`.
* Run `python manage.py migrate`.
* Run `python manange.py runserver` to start the backend server.
* Change directory to `vitareact/` to navigate to the frontend directory.
* Create `.env`file set following variables - 
    * `REACT_APP_API=http://127.0.0.1:8000/api/`
    * `REACT_APP_FRONTEND=http://localhost:3000/`
    * `REACT_APP_BACKEND=http://localhost:8000`
    * `REACT_APP_FB_CLIENT_ID`
    * `REACT_APP_FB_CLIENT_SECRET`
    * `REACT_APP_FB_APP_ID` - FB login API
* Value of `REACT_APP_FB_CLIENT_ID`and `REACT_APP_FB_CLIENT_SECRET` you will get by making new entry in Applications Model in Django Admin (Client Type - Confidential, Authorization grant type - Resource owner password-based and User)
* Run `npm install` to install all the react dependencies.
* Run `npm start` to run the frontend server.
* Now you good to go.
## Tech Stack
* **Backend** - Django Rest Framework.
* **Frontend** - React.js.
* **Database** - SQlite3.
* **Video Database** - AWS S3 Bucket.
* **Payment Gateway** - Braintree.

### Team : webPLASH
* Aman Tibrewal
* Harshit Gangwar
