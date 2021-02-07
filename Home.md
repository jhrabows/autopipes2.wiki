Welcome to the autopipes2 wiki!
This project will create a baseline for future development.

* Copy Autopipes2 source from SVN
* Replace ant build with maven build. Use Jdk 8. Changes: @Override annotation no longer compiles. Moving xml from java to resources. Core/servlet unit tests can be broken for now (need to upgrade junit). Renamed core project since default Eclipse import collides with servlet project. Moved web resources to main/webapp

