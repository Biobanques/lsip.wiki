#Features
This describes the main features of LSIP.


##Patients, sources and users management
Reachable only for server admin.

Sources and users : displays a link to manually create items.

Sources, users and patients : display a list of items, with update and delete buttons.

###To Create a new entire source :
- Create source admin(user with profile 2).
- Create source third party application (user with profile 3)
- Create source with source admin id as 'admin' field, and source 3rd party id as 'webapp' field.

##Rapprochements management
Available for server admin only.

Displays a list of possible rapprochements, with confirm/wait/cancel action.

##Fusions management
Reachable by server admin and biobank admins.
Displays a list of possible fusions, with confirm/wait/cancel action. All displayed for server admin, filtered by biobank for biobank admin.

##Import XML

For server admin only.

This runs command to scan import folder and import content of xml files detected.

***This command can take several minutes***

##Rapprochement detection

Reachable by server admin only.

Runs command to detect and save rapprochements on whole database.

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
    $patient->id = null;
    $patient->birthName = null;
    $patient->useName = null;
    $patient->firstName = null;
    $patient->birthDate = null;
    $patient->sex = null;

Source must be defined with 3rd party app id.

- getRapprochedId($sessionKey, $baseId) :

Returns an array of all ids detected in validated rapprochements, concerning provided id.
