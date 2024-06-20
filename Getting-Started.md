### Installation and Setup
To be able to run this server locally, you need to have Node.js installed. You can download the prebuilt installer from <a href="https://nodejs.org/en/download/prebuilt-installer" target="_blank">here</a>. Since this version comes with the node package manager (npm), there is no need to install it separately.

First, clone the repository by entering the below command in the terminal:
```
git clone https://github.com/aadium/web-scraping-demo.git
```
Next, you can navigate to the api folder within the project, and enter the following command in the terminal:
```
npm install
```
This will install all the dependencies used by the api project.

You can then run the server by entering the below commmand in the terminal:
```
npm start
```
This will start the server using nodemon, which hot-reloads when the source code is changed.

Additionally, you can also click on the below link to view and run the API in postman:<br>
[<img src="https://run.pstmn.io/button.svg" alt="Run In Postman" style="width: 128px; height: 32px;">](https://app.getpostman.com/run-collection/27496888-1da196c3-6aed-4c2f-8fe3-6108ffa08814?action=collection%2Ffork&source=rip_markdown&collection-url=entityId%3D27496888-1da196c3-6aed-4c2f-8fe3-6108ffa08814%26entityType%3Dcollection%26workspaceId%3D2bf9ba9f-dce8-4687-99ef-23fe5c15a33c)

### Headers
A lot of the APIs utilize the bearer token authorization header. It is a token that is generated upon sign in, and used to authenticate the user before the API call, and thus secure the endpoint. You can paste the token in the Authorization tab after clicking on the collection name from the left-side menu.

More details about each API endpoint can be found in the Auth and Scraper pages.