### Introduction

The platform is written as a single page app. In other words, the entire JS + HTML files of the app is only served once by the Rails Applications (unless the client hits reload) and navigation between pages are coordinated by angular state and new data is requested through JSON post requests with the backend applications.

#### Frontend

The Frontend component of the app is written with Angular.JS. The files are placed inside app->assets->javascript. Each folder inside javacsript is an individual state. The folders within each state is a nested state. Within each folder, there is a HTML template file, a routes file, and a controller file. 

#### Backend

The backend component of the app is written with Ruby on Rails. The Applications#introduction is the only Rails state specifically called by the application. All other functions are AJAX requests for specific JSON objects. The Rails Applications is used to model data and send specific server requests back to the frontend.