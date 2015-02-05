#Features
This describes the main features of LSIP.

##Patients management
Reachable by server admin and biobank admins.
Display a list of items, with update and delete buttons.

##Rapprochements management
Reachable by server admin and biobank admins.
Displays a list of possible rapprochements, with confirm/wait/cancel action.

##Fusions management
Reachable by server admin and biobank admins.
Displays a list of possible fusions, with confirm/wait/cancel action. All displayed for server admin, filtered by biobank for biobank admin.

##Upload of patients files
Reachable by server admin and biobank admins.
Displays a form to upload xml patients files. An example of file is available.
Files are only stored on server, waiting for system admin integration (see 

##Administration
Available for server admin only.

###Users management
Displays a list of users, with update and delete buttons.

Displays a link to create new users.

###Sources management
Displays a list of sources, with update and delete buttons.

Displays a link to create new sources.

####To Create a new entire source :
- Create source admin(user with profile 2).
- Create source third party application (user with profile 3)
- Create source with source admin id as 'admin' field, and source 3rd party id as 'webapp' field.

###Rapprochement detection

Runs command to detect and save rapprochements on whole database.

***This command can take several minutes***

###Import of XML files
Available only if files are present in import folder.

Displays a list of uploaded files in a confirm dialog box.

After validation, runs command to scan import folder and import content of xml files detected.

Imported files are saved in a subfolder called 'saved', and treated files in a subfolder called 'treated'.

In treated files, patients informations are replaced with SIP patient id, other informations stay unchanged.


***This command can take several minutes***



##Webservices
LSIP webservices use SOAP protocol. WSDL is reachable at url www.lsipUrl.com/index.php?r=webService/getWs, by 'webapp' users.

The first action tu consume webservices is to login by method login('login','pwd'). Then you get a token to needed by the two following methods :
- getIdWs($token,$patient) :

This method returns an patient id from provided datas. If none or more than one id are found, it creates a new patient if possible and return its id.

$patient is an object designed as a lsip Patients object :


    $patient = (object) null;
    $patient->id = null;
    $patient->source = '1'; //à identifier en fonction de l'app
    $patient->sourceId = null;
    $patient->birthName = null;
    $patient->useName = null;
    $patient->firstName = null;
    $patient->birthDate = null;
    $patient->sex = null;

Source must be defined with 3rd party app id.

- getRapprochedId($sessionKey, $baseId) :

Returns an array of all ids detected in validated rapprochements, concerning provided id.
