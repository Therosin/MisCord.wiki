# Development
***


__Developing or Building Locally__:
_NOTE: Requires Docker installed locally_

1. Clone this repo `git clone https://github.com/Therosin/MisCord.git` to a local directory
2. Create a `.env` file with the following values:
   ```
    #Set Dicord Bot Config
    DISCORD_TOKEN=Your_Bot_Discord_Token
    DISCORD_OWNER_ID=Your_Bot_Owner_Discord_Id
    DISCORD_PREFIX="m>"

    #Set MongoDB Database Info
    MONGO_URI=Your_Mongo_db_Hostname
    MONGO_DBNAME=Your_Mongo_db_DatabaseName
    MONGO_USER=Your_Mongo_db_Username
    MONGO_PASSWORD=Your_Mongo_db_Password

    #Set Steam WebAPI Key
    STEAM_APIKEY=Your_Steam_WebAPI_Token

    # Some Alphanumeric String used for DB encryption (Must be 32 chars)
    SECRET=Your_DB_Secret
   ```
3. run the project 
  1. using docker compose
     * `docker-compose up --build`
     * make changes (you can edit and add new commands by using the `{prefix} reload {command category}` command
       but adding new categories or removing existing commands requires restarting the node process.

  2. using vs-code (Recommended: this is how we do it)
     * open the `MisCord.code-workspace` file
     * start the included dev-container. 
     * run `node sharder.js` to start the bot. same rules apply to changes as with docker compose method.
