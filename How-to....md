Here is a list on recipes on how to do simple task when developing on fabric8-ui.
I strongly recommend you read the [README](https://github.com/fabric8io/fabric8-ui/blob/master/README.md) first.

# How to (for fabric8-ui)

### How to run local UI with PROD forge
Forge backend only work with PROD. don't try it on prod-preview

* For the UI:
```
git clone git@github.com:fabric8-ui/fabric8-ui.git
npm install
source environments/openshift-prod-cluster.sh
```

### How to run local UI with local forge
	
* For the UI:
```
git clone git@github.com:fabric8-ui/fabric8-ui.git
npm install
source environments/openshift-prod-cluster.sh
export FABRIC8_FORGE_API_URL=http://localhost:8080
```
* Forge backend
```
git clone git@github.com:fabric8io/generator-backend.git
cd generator-backend
export OPENSHIFT_API_URL=https://api.starter-us-east-2.openshift.com:443
export KEYCLOAK_SAAS_URL=https://sso.openshift.io/
mvn install
./run.sh
```
then go to: http://localhost:3000/

> NOTE: 
> * If you want to build the fabric8-generator add-on from snapshot use `mvn install -Pgenerator-snapshot`
> * If you want to debug replace `./run.sh` by `./debug.sh` and use remote debug on your IDE.

### How to test a local change in planner end to end?

1/ Point to local env in fabric8-ui: 
```
export FABRIC8_WIT_API_URL="http://localhost:8080/api/"
export FABRIC8_REALM="fabric8-test"
```

2/ In almighty-go, go to your PR branch
```
cd ~/workspace/go/src/github.com/almighty/almighty-core
git checkout MY_BRANCH
```
(optionally) flush the DB
```
make dev
```

3/ in fabric8-ui
```
cd ~/workspace/fabric8-ui
npm i
```
Note: both fabric8-ui and fabric8-planner should be placed in sibling folders

4/ in fabric8-planner
```
cd ~/workspace/fabric8-planner
npm i
scripts/run-planner.sh -r
```
the script will do for you:
* create a folder `dist-watcher` 
* link it to fabric8-ui)
* go to fabric8-ui and  run `npm start`

### How to work on dependent module from fabric8-ui 
* use npm link
```
cd ~/projects/dependency 
npm link                 
cd ~/projects/myproject
npm link dependency             # links to your local dependency
```
* to unlink
```
npm unlink dependency
npm install
```

* find if still some linked module
```
find node_modules -maxdepth 1 -type l -ls
```

# How to for [fabric8-wit](https://github.com/fabric8-services/fabric8-wit) backend

### How to reinit DB on fabric8-wit
```
docker rm -f almightycore_db_1 && docker-compose up -d db
make dev
```
### How to access Almighty DB
* Method1: if you have psql locally installed:
```
psql -h 127.0.0.1 -d postgres -U postgres -W 
```
* Method2: running psql within docker
```
docker exec -it almightycore_db_1 bash -c psql
```

### How to run one unit test
```
ALMIGHTY_RESOURCE_DATABASE=1 ALMIGHTY_DEVELOPER_MODE_ENABLED=true  go test github.com/almighty/almighty-core/controller -v -run TestSuiteWorkItemLink -testify.m TestCreateAndDeleteWorkItemLinkOK
```
will run all test suite starting with `TestSuiteWorkItemLink` and within those, all the tests starting with `TestCreateAndDeleteWorkItemLinkOK`

### How to re-generate design
```
make clean-generated && make generate
```
### How to draw a diagram of the DB
* `brew install graphviz`
* `brew install postgres`
* Download https://jdbc.postgresql.org/download/postgresql-42.1.1.jar
* Download https://sourceforge.net/projects/schemaspy/files/schemaspy/SchemaSpy%205.0.0/schemaSpy_5.0.0.jar/download?use_mirror=kent&r=https%3A%2F%2Fsourceforge.net%2Fprojects%2Fschemaspy%2Ffiles%2Fschemaspy%2F&use_mirror=kent 
* Copy both jar in current directory
```
 java -jar schemaSpy_5.0.0.jar -t pgsql -db postgres -host 127.0.0.1 -u postgres -p mysecretpassword -o ./schemaspy -dp postgresql-42.1.1.jar -s public -noads
```