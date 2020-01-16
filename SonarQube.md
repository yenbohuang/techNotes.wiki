# Building SonarQube and Jenkins on CentOS

Moved to [[Building SonarQube and Jenkins on CentOS]]

# Using SonarQube in a Developer's Daily Life

## IDE Plugins

TBD
<http://www.sonarlint.org/>

## Command-Line Tool

TBD
<http://www.sonarlint.org/commandline/index.html>

# Troubleshooting

## SonarQube Related

### Adjust SonarQube Log Level

Add this property in "Analysis properties" or "sonar-project.properties". The supported log levels are DEBUG and TRACE.
```
sonar.log.level=DEBUG
```

Refer to this link for other details:
* <http://docs.sonarqube.org/display/SONAR/Analysis+Parameters>

### Dependency-Check report is empty

There are some compatibility issues with SonarQube 6.x for now, and the report cannot be displayed on SonarQube correctly.

Refer to this link for other details:
* <https://github.com/stevespringett/dependency-check-sonar-plugin/issues/23>

## Python Related

### Pylint rule '?' is unknown in Sonar

Pylint displays this log for deactivated rules and it is okay to ignore.
You can search the rule number by search input box under SonarQube "Rules" tab. 
```
22:43:24 INFO: Sensor org.sonar.plugins.python.pylint.PylintSensor
22:43:29 WARN: Pylint rule 'W1401' is unknown in Sonar
```

Refer to this link for other details:
* <http://stackoverflow.com/questions/24455176/pylint-rule-is-unkown-to-sonar>

## SBT Related

Moved to [[SBT]].