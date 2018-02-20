# Mac
The following maven goals were used to add the 14.2.0 lft libraries to the local maven cache (.m2) for IntelliJ 2016.3.4 on a Apple Mac

The lines below were executed using IntelliJ UI.

install:install-file -Dfile="/Applications/LeanFT/sdk/Java/com.hp.lft.sdk-standalone.jar" -DgroupId=com.hp.lft -DartifactId=sdk -Dversion=14.2.0 -Dpackaging=jar

install:install-file -Dfile="/Applications/LeanFT/sdk/Java/com.hp.lft.sdk-javadoc.jar" -DgroupId=com.hp.lft -DartifactId=sdk -Dclassifier=javadoc -Dversion=14.2.0 -Dpackaging=jar

install:install-file -Dfile="/Applications/LeanFT/sdk/Java/com.hp.lft.unittesting.jar" -DgroupId=com.hp.lft -DartifactId=unittesting -Dversion=14.2.0 -Dpackaging=jar

install:install-file -Dfile="/Applications/LeanFT/sdk/Java/com.hp.lft.verifications.jar" -DgroupId=com.hp.lft -DartifactId=verifications -Dversion=14.2.0 -Dpackaging=jar

install:install-file -Dfile="/Applications/LeanFT/sdk/Java/com.hp.lft.report.jar" -DgroupId=com.hp.lft -DartifactId=report -Dversion=14.2.0 -Dpackaging=jar

install:install-file -Dfile="/Applications/LeanFT/Selenium SDK/Java/com.hpe.lft.selenium.jar" -DgroupId=com.hpe.lft -DartifactId=selenium-sdk -Dversion=14.2.0 -Dpackaging=jar

install:install-file -Dfile="/Applications/LeanFT/Selenium SDK/Java/com.hpe.lft.selenium-javadoc.jar" -DgroupId=com.hpe.lft -DartifactId=selenium-sdk -Dversion=14.2.0 -Dpackaging=jar -Dclassifier=Javadoc
