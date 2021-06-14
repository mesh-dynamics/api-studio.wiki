1. Download pat-generator-1.0-SNAPSHOT-jar-with-dependencies.jar and tokengenerator.conf from `https://github.com/cube-io-corp/meshd-complete/tree/main/utils/token-generator`
2. Substitute the DB connection info values in tokengenerator.conf with the values used during installation.
3. Query the customers table in the DB and fetch the id against the mail id used to register for MeshD.

   `select id from customers where email = 'sample@meshd.com';`
4. Run the jar with java -jar pat-generator-1.0-SNAPSHOT-jar-with-dependencies.jar
   
   When prompted for `config path`, provide the path of the tokengenerator.conf

   When prompted for `Customer Id`, provide the id got from step 3.

5. This should display the auth key in the prompt. Please save and use it.