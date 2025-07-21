After making front-end changes, you can run tests by following these steps:

In one terminal from root (app):
- 1. Docker compose up --build

In another terminal from root (app):
- 1. Run 'docker ps'
- 2. Copy front-end container name/id
- 3. Run 'docker exec -it `container-name` npm test'