# Welcome to Movies World!

Application is Create-react-app. It's on MERN stack

Database: MongoDB
Backend framework: NodeJS
FrontEnd framework: ReactJS
WebServer: Express

For additional node module packages please refer package.json file

Client side routing is being performed by react router.
API are being served by NodeJS at 4000 port

## Home Screen
	
	Screen user will be able to browse through few of the movies that are listed. 

	For enhancing the user view, N number of movies can be added using static JSON within the application.

	All the movies listed in home screen using a static JSON file. Which can be modified and application can be deployed once again.

### Read Page
	In read screen user will be able to view all the movie which are present in MongoDB (database).

	User can perform some actions like EDIT and DELETE a movie.
	EDIT action will help the user to alter the movie information in the database.
	DELETE action will allow the user to delete the movie from the database.

#### Create Page
	In create screen user will be able to add new movie to the MongoDB database.
	For adding movie to the database user needs to provide few information such as 
	Title of the movie
	Year
	Poster

	Once the user provides all the information then user will be allowed to add movie to the database.

	Error Case: If the user is unable to add movie to the database then it will display a message. 
	
	Successfully done : If the user able to add movie to the database then it will clear all the user inputs.

	Post addition of a movie to database, user will be able to browse the movie via Read Screen.

