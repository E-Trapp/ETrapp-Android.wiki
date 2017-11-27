-- [AUTHOR] E-trapp team
-- [DATE WRITTEN]: 2017-11-15
-- [INFO] First DataModel the ETrapp Application.
-- Creation the Table Models on the PostGreeSql Database.
-- [Modifications]
-- [AUTHOR] [DATE]
-- [AUTHOR] [DATE]
-- [AUTHOR] [DATE]


CREATE DATABASE etrapp
\c etrapp
SELECT current_database(); 


-- ****************************************************************************************************
-- ***********************************          Creation Tables       ***********************************
-- ****************************************************************************************************

CREATE TABLE Category(
    Id serial  PRIMARY KEY,
    Title varchar(255) NOT NULL
);

CREATE TABLE Event (
    Id serial PRIMARY KEY,
    Title varchar(255) NOT NULL,
    EventPic varchar(255),
    CreateDate date NOT NULL,
    CloseDate date,
    UserId integer NOT NULL,
    CategoryId integer NOT NULL,
    visible boolean NOT NULL
);


CREATE TABLE StreamMessage(
    Id serial  PRIMARY KEY,
    EventId integer NOT NULL,
    Message varchar(255) NOT NULL
);

CREATE TABLE Subscribe (
    Id serial  PRIMARY KEY,
    UserId integer NOT NULL,
    EventId integer NOT NULL
);

CREATE TABLE Role (
    Id serial  PRIMARY KEY,
    Name varchar(255) NOT NULL
);

CREATE TABLE UsersEtrapp (
    Id serial PRIMARY KEY,
    Name varchar(255) NOT NULL,
    Username varchar(255) NOT NULL,
    Email varchar(255) NOT NULL,
    Phone varchar(255) NOT NULL,
    Avatar varchar(255),
    RoleId Integer NOT NULL,
    password varchar(255) NOT NULL
);

CREATE TABLE Follow (
    Id serial  PRIMARY KEY,
    UserId integer NOT NULL,
    FollowedId integer NOT NULL
);







-- ****************************************************************************************************
-- ***********************************          Creation Constraints   ***********************************
-- ****************************************************************************************************


ALTER TABLE UsersEtrapp
   ADD CONSTRAINT FK_Users_Role
   FOREIGN KEY (RoleId) 
   REFERENCES Role(Id);

ALTER TABLE Subscribe
   ADD CONSTRAINT FK_Subscribe_Event
   FOREIGN KEY (EventId) 
   REFERENCES Event(Id);

ALTER TABLE Follow
   ADD CONSTRAINT FK_Follow_FollowUser
   FOREIGN KEY (UserId) 
   REFERENCES UsersEtrapp(Id);

ALTER TABLE Follow
   ADD CONSTRAINT FK_Follow_FollowFollowed
   FOREIGN KEY (FollowedId) 
   REFERENCES UsersEtrapp(Id);

ALTER TABLE Event
   ADD CONSTRAINT FK_Event_Category
   FOREIGN KEY (CategoryId) 
   REFERENCES Category(Id);

ALTER TABLE Event
   ADD CONSTRAINT FK_Event_User
   FOREIGN KEY (UserId) 
   REFERENCES UsersEtrapp(Id);

ALTER TABLE StreamMessage
   ADD CONSTRAINT FK_StreamMessage_Event
   FOREIGN KEY (EventId) 
   REFERENCES Event(Id);

ALTER TABLE Subscribe
   ADD CONSTRAINT FK_Subscribe_User
   FOREIGN KEY (UserId) 
   REFERENCES UsersEtrapp(Id);

-- ****************************************************************************************************
-- ***********************************             Delete            ***********************************
-- ****************************************************************************************************

DROP TABLE StreamMessage;
DROP TABLE Follow;
DROP TABLE Subscribe;
DROP TABLE Event;
DROP TABLE UsersEtrapp;
DROP TABLE Role;
DROP TABLE Category;


listar all tables
\d

-- ****************************************************************************************************
-- ***********************************             Insertions             ***********************************
-- ****************************************************************************************************

-- ********** CATEGORY
INSERT INTO Category(Title) VALUES (‘Esportes’);
INSERT INTO Category(Title) VALUES (‘Cultural’);
INSERT INTO Category(Title) VALUES (‘Manifestaciones’);
INSERT INTO Category(Title) VALUES (‘Apresentaciones’);
INSERT INTO Category(Title) VALUES (‘Congress’);
INSERT INTO Category(Title) VALUES (‘Meeting’);
INSERT INTO Category(Title) VALUES (‘Seminary’);
INSERT INTO Category(Title) VALUES (‘Courses’);

-- ********** Role
INSERT INTO Role(Name) VALUES (‘Administrador’);
INSERT INTO Role(Name) VALUES (‘User’);

-- ********** UsersEtrapp
INSERT INTO UsersEtrapp (Name, Username, Password, Email, Phone, Avatar, RoleId) VALUES (‘Tan’, ‘Kin Tat’, ‘tan’,‘tankintat@gmail.com’, ‘’, ‘’, 1);
INSERT INTO UsersEtrapp (Name, Username, Email, Phone, Avatar, RoleId) VALUES (‘Joao’, ‘Pereira’, ‘tan’, ‘joaopereira@hotmail.com’, ‘’, ‘’, 2);
INSERT INTO UsersEtrapp (Name, Username, Email, Phone, Avatar, RoleId) VALUES (‘Abenilde’, ‘Pires dos Santos’, ‘tan’, ‘abenildep@hotmail.com’, ‘’, ‘’, 2);
INSERT INTO UsersEtrapp (Name, Username, Email, Phone, Avatar, RoleId) VALUES (‘Aclésia’, ‘Maria Pires Francisco’, ‘tan’,  ‘clep211@hotmail.com ’, ‘’, ‘’, 2);
INSERT INTO UsersEtrapp (Name, Username, Email, Phone, Avatar, RoleId) VALUES (‘Adérito’, ‘Bonfim Borges’, ‘tan’, ‘aderitobonfim@yahoo.fr’, ‘’, ‘’, 2);
INSERT INTO UsersEtrapp (Name, Username, Email, Phone, Avatar, RoleId) VALUES (‘Adérito’, ‘Santana’, ‘tan’, ‘aderitosantana@hotmail.com’, ‘’, ‘’, 2);
INSERT INTO UsersEtrapp (Name, Username, Email, Phone, Avatar, RoleId) VALUES (‘Adilson’, ‘Teodoro da Mata’, ‘tan’, ‘adilmata77@hotmail.com’, ‘’, ‘’, 2);
INSERT INTO UsersEtrapp (Name, Username, Email, Phone, Avatar, RoleId) VALUES (‘Aida’, ‘Quaresma de Sousa’, ‘tan’, ‘aida.quaresma@hotmail.com’, ‘’, ‘’, 2);


-- ********** Follow
INSERT INTO Follow(UserId, FollowedId) VALUES (1, 1);
INSERT INTO Follow(UserId, FollowedId) VALUES (1, 2);
INSERT INTO Follow(UserId, FollowedId) VALUES (2, 3);
INSERT INTO Follow(UserId, FollowedId) VALUES (2, 4);
INSERT INTO Follow(UserId, FollowedId) VALUES (2, 5);
INSERT INTO Follow(UserId, FollowedId) VALUES (2, 6);


-- ********** Event
INSERT INTO Event (Title , EventPic , CreateDate, CloseDate, UserId, CategoryId) VALUES (‘Manisfestacion Catalunya Lleida - Rambla Daragó’, ‘’, ‘2017-11-15’, ‘2017-11-15’, 1, 3);
INSERT INTO Event (Title , EventPic , CreateDate, CloseDate, UserId, CategoryId) VALUES (‘Barça vs Real Madrid’, ‘’, ‘2017-11-15’, ‘2017-11-15’, 2, 1);
INSERT INTO Event (Title , EventPic , CreateDate, CloseDate, UserId, CategoryId) VALUES (‘Lollapalooza’, ‘’, ‘2017-11-15’, ‘2017-11-15’, 3, 4);
INSERT INTO Event (Title , EventPic , CreateDate, CloseDate, UserId, CategoryId) VALUES (‘Lollapalooza’, ‘’, ‘2017-11-15’, ‘2017-11-15’, 3, 4);
INSERT INTO Event (Title , EventPic , CreateDate, CloseDate, UserId, CategoryId) VALUES (‘TomorrowLand’, ‘’, ‘2017-11-15’, ‘2017-11-15’, 3, 4);

-- ********** StreamMessage
INSERT INTO StreamMessage (EventId, Message) VALUES (5, ‘Thats so awesome, it makes great wheather and lets go to the party !’);
INSERT INTO StreamMessage (EventId, Message) VALUES (5, ‘Night all, till tomorrow Tricia x.’);
INSERT INTO StreamMessage (EventId, Message) VALUES (5, ‘Electronic music is nothing but @davidguetta @afrojack @dimitrivegas @likemike #Ultra #Tomorrowland.’);
INSERT INTO StreamMessage (EventId, Message) VALUES (5, ‘Soon more David Guetta will take the stage.’);
INSERT INTO StreamMessage (EventId, Message) VALUES (5, ‘SOOO AWESOME, PLAYING X SONG !’);

-- ********** Subscribe
INSERT INTO Subscribe(UserId, EventId) VALUES (1, 2);
INSERT INTO Subscribe(UserId, EventId) VALUES (2, 1);


-- ****************************************************************************************************
-- ***********************************             JSON            ***********************************
-- ****************************************************************************************************

-- ********** Category
var categories = [
{ id: 1, title: “Esportes” },
{ id: 2, title: “Cultura” },
{ id: 3, title: “Manisfestaciones” },
{ id: 4, title: “Apresentaciones” },
{ id: 5, title: “Congress” },
{ id: 6, title: “Meeting” },
{ id: 7, title: “Seminary” },
{ id: 8, title: “Course” }
];

-- ********** Role
var roles = [
{ id: 1, title: “Administrador” },
{ id: 2, title: “User” },
];

-- ********** Follow
var follows = [
{id: 1, userid: 1, followedid: 1},
{id: 2, userid: 1, followedid: 2},
{id: 3, userid: 2, followedid: 3},
{id: 4, userid: 2, followedid: 4},
{id: 5, userid: 2, followedid: 5},
{id: 6, userid: 2, followedid: 6}
];

-- ********** UsersEtrapp
var users = [
	{ id: 1, name: ‘Tan’, username: ‘Kin Tat’, email: ‘tankintat@gmail.com’, phone: ‘’, avatar: ‘’, roleid: 1 },
{id: 2, name:‘Joao’, surname: ‘Pereira’, email: ‘joaopereira@hotmail.com’, phone: ‘’, avatar: ‘’, roleId: 2},
{id: 3, name:‘Abenilde’, surname: ‘Pires dos Santos’, email: ‘abenildep@hotmail.com’, phone: ‘’, avatar: ‘’, roleId: 2},
{id: 4, name:‘Aclésia’, surname: ‘Maria Pires Francisco’, email: ‘clep211@hotmail.com’, phone: ‘’, avatar: ‘’, roleId: 2},
{id: 5, name:‘Adérito’, surname: ‘Bonfim Borges’, email: ‘aderitobonfim@yahoo.fr’, phone: ‘’, avatar: ‘’, roleId: 2},
{id: 6, name:‘Adérito’, surname: ‘Santana’, email: ‘aderitobonfim@yahoo.fr’, phone: ‘’, avatar: ‘’, roleId: 2},
{id: 7, name:‘Adilson’, surname: ‘Teodoro da Mata’, email: ‘adilmata77@hotmail.com’, phone: ‘’, avatar: ‘’, roleId: 2},
	{id: 8, name:‘Aida’, surname: ‘Quaresma de Sousa’, email: ‘aida.quaresma@hotmail.com’, phone: ‘’, avatar: ‘’, roleId: 2}
];

-- ********** Follow
var follows = [
	{userid: 1, followedid: 1},
	{userid: 1, followedid: 2},
	{userid: 2, followedid: 3},
	{userid: 2, followedid: 4},
	{userid: 2, followedid: 5},
	{userid: 2, followedid: 6}
];


-- ********** Event
var events = [
	{title:‘Manisfestacion Catalunya Lleida - Rambla Daragó’, eventpic: ‘’, createdate: ‘2017-11-15’, closedate: ‘2017-11-15’, userid: 1, categoryid: 3 },
	{title: ‘Barça vs Real Madrid’, eventpic: ‘’, createdate: ‘2017-11-15’, closedate: ‘2017-11-15’, userid: 2, categoryid: 1 },
	{title: ‘Lollapalooza’, eventpic: ‘’, createdate: ‘2017-11-15’, closedate: ‘2017-11-15’, userid: 3, categoryid: 4},
{title: ‘Lollapalooza’, eventpic: ‘’, createdate: ‘2017-11-15’, closedate: ‘2017-11-15’, userid: 3, categoryid: 4},
	{title: ‘TomorrowLand’, eventpic: ‘’, createdate: ‘2017-11-15’, closedate: ‘2017-11-15’, userid: 3, categoryid: 4}
];

-- ********** StreamMessage
var streammessages = [
	{eventid: 5, message: ‘Thats so awesome, it makes great wheather and lets go to the party !’},
	{eventid: 5, message: ‘Night all, till tomorrow Tricia x.’},
	{eventid: 5, message: ‘Electronic music is nothing but @davidguetta @afrojack @dimitrivegas @likemike #Ultra #Tomorrowland.’},
	{eventid: 5, message: ‘Soon more David Guetta will take the stage.’},
	{eventid: 5, message: ‘SOOO AWESOME, PLAYING X SONG !’},
];


-- ********** Subscribe
var subscribes = [
{ userid: 1, eventid: 2},
{ userid: 2, eventid: 1}
];
INSERT INTO Subscribe(UserId, EventId) VALUES (1, 2);
INSERT INTO Subscribe(UserId, EventId) VALUES (2, 1);
