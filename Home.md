# How to upgrade your blog?
Recommended prerequisite:
Although the default behavior of Deployment options is to persist the files not included in the repository, I tend to back up my database by downloading it. You can use your preferred method for doing backups.

1. Merge `solvsoftware/Ghost-Azure` with your fork.
2. Make sure `WEBSITE_NODE_DEFAULT_VERSION` app setting is set to whatever the value is in [Resource template](https://github.com/solvsoftware/Ghost-Azure/blob/azure/azuredeploy.json). By the time of writing it is `8.9.3`.
3. Execute `npm rebuild` to rebuild the packages in order to be used with the current version of Node.js.(Not needed if you didn't change the version in Step 2.)
4. Execute the following version of db.js in order to update the database. This will make a copy of your database before starting the process.
```javascript
var KnexMigrator = require('knex-migrator');
var knexMigrator = new KnexMigrator({
    knexMigratorFilePath: __dirname
});

//knexMigrator.init();
knexMigrator.migrate();
```

