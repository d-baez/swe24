# SWE - Fa'24 Project - WonderLens
repository for our SWE term project


## Table of contents
1. [Project Description](#project-description)
2. [Requirements](#requirements)
3. [How to run the project](#How-to-run-the-project)  


## Project Description:
**WonderLens - Online sunglasses shopping platform**  
*vision through the looking glass*
- The platform will allow users to browse and purchase sunglasses  
- demo link https://youtu.be/iXMZcwfyWeA?feature=shared


## Requirements:
- PayPal sandbox account
  - developer account, create an API, and copy the client ID and secret ID
  - https://developer.paypal.com/api/rest/
- Smarty Streets account for address validation
  - Create an account and get an API key
  - https://smartystreets.com/docs/cloud/us-street-api
- MySQL Workbench

## How to run the project:
1. Clone / download the repository
   1. Create a `.env` file in the project root and add your credentials for the [requirements](#requirements). Keep this file private; it is excluded from Git.
   2. make sure you have your MySQL server running
2. Open the terminal and navigate to the project directory
3. Run the following command:
    ```
    npm start
    ```
4. Open `http://localhost:3000` in your browser.
5. Enjoy the project!
