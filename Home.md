# Deakin React Cloud Boilerplate

A boilerplate for Deakin Launchpad projects.

## Table of Contents

 - Getting started
 - Installation
 - Usage

## Getting started
This project was bootstrapped with [Create React App](https://github.com/facebook/create-react-app). 

## Installation

#### Install Script

The install script will install package related to the project. Before setting up, [Install](https://nodejs.org/en/download/) nodeJS or run below script on your terminal to check node version on your machine.

    node -v

#### Install packages

    npm install

#### Start React app

    npm start

Runs the app in the development mode.  
Open  [http://localhost:3000](http://localhost:3000/)  to view it in the browser.

The page will reload if you make edits.  
You will also see any lint errors in the console.

## Usage

### Redux

Redux is a state management tool. We will be using Redux to manage the user login state across the application.

#### Types of login

There are 2 types of login in boilerplate,

 1. App.js: `accessTokenLogin()`

    Params: token stored in local storage retrieved from app helper
    Return: Response from server
        
2.  login.jsx: `login()`
    Parmas: data{username, password}
    Return: Response from server

### Environment variables
1.  .env file: we can define react enviorment vairables in here. 
2. jsconfig: autocomplete the file path while importing files.

### Environment variables using .env, .env.development.local, etc
### jsconfig.json
### .editorconfig
### App.js
3 components:
1. header
2. main
3. footer