# Working Environment Setup
1. Clone the repository.
2. Make sure to checkout to the development branch with the following command:
```
git checkout development
```
3. Install YARN (if not installed) > [Yarn Installation](https://yarnpkg.com/en/docs/install)
4. Run ```yarn``` command to install backend packages in your terminal being in the root of the project.
5. cd into ./app folder and run ```yarn``` command to install frontend packages.
6. Install MariaDB (if not installed).
7. Create ```.env``` file in the root of the project and copy ```.env.example``` contents to it.
8. Create DB and user for this particular DB according to this [guide](https://matomo.org/faq/how-to-install/faq_23484/)
9. Configure ```.env``` variables with your DB data
10. Run ```yarn migrate``` command in the root of the project to initialize & migrate DB tables. If you face any errors at this step, make sure you are able to connect to your DB by double-checking your DB settings in .env

> To run the API server in development mode (via *Nodemon*) run the following command in the root of the project: ```yarn dev```

> To run the API server in production mode run the following command in the root of the project: ```yarn prod```

> To run react app run the following command in ./app directory: ```yarn start```