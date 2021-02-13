### Setup for Local Development

##### Postgres DB
1. Download PostgresDB.
2. Start Postgres service via command line or GUI.
   - example (cmd): `postgres -D /usr/local/var/postgres`
3. Run Postgres via command line or GUI. 
   - example (cmd): `psql -U postgres`
4. migrate database by using the `init.sql` script in `/server/migration` folder
   - example (cmd): `\i <path_to_this_init.sql_file>`

##### Conguration
1. Find a file named `.env.template` in the `/server` folder.
2. Copy and paste this file into the same directory, i.e. `/server`.
3. rename it as `.env`
4. replace {user}, {password}, and {database} based on your Postgres DB setup.


### How to run the app?
1. Clone `rentr`
2. Checkout to the backend directory `/server`
3. `npm run dev`

### How to use the ESlint & fix all formatting issues?
1. `npm run eslint:fix`

### How to run the test?
1. `npm run test`