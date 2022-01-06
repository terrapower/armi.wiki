This is a place to keep track of lessons learned and general tips for developing an ARMI framework application.

# Sphinx Documentation

- When building documentation using Sphinx (`make html`) on an internal ARMI application at TerraPower, a perceived logging issue was uncovered. When creating the Sphinx `conf.py` file the application was configured using `app.configure()`. This was thought to be a bug in ARMI's `RunLogger` in https://github.com/terrapower/armi/issues/518. After doing more exploration and debugging the problem further, it was discovered that you _shouldn't_ configure the application in the `conf.py` file or you will run into logging Exceptions.

 