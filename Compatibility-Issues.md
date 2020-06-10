Putting together a full application front to end can at times be a challenge due to compatibility issues between Java modules, the Java application server, the Java version, the development environment and IDE being used, and the operating systems of the various environments.  These challenges also provide some insight into why a project does not always utilize the latest versions of every artifact.  As a point of interest, this page documents a few of those challenges encountered during the development of this project.

## Eclipse - Long path name problems (Eclipse bug 559701)

Eclipse was chosen as the primary IDE for the project.  The primary development computers are running Windows 7.  The latest versions of Eclipse use some path names that exceed limits of the operating system.  Until resolved, this limited the Eclipse version to Eclipse JEE 2019-12.  This also limits Java support to no later than OpenJDK 13.

## Payara JDK Support

Payara was chosen as the primary application server to run the application.  The later versions of Payara currently further limit the Java version to no later than OpenJDK 11.

## Payara stax2 Issue (Payara GitHub issue 4060)

An internal issue with Payara and stax2 cause issues when using jackson.  This necessitated either finding a different application server, implementing a workaround, or downgrading Payara to an earlier version.  For the time being, the Payara version was downgraded to 5.183.  This further limited the Java version.  Java version was set for Oracle JDK 8u191 (at the time, this was a convenience as 8u191 was already set up on all of the systems being used for the project).

## TLS Connection Failure with Oracle JDK 8u191 (Payara GitHub issue 3284)

A separate issue relating to a TLS failure necessitated another minor Java version change from 8u191 to 8u181.  At this point, most of the problems encountered are in one way or another linked to Payara, so moving to a different application server will be considered in the future.  For now, the application is stable with Payara 5.183 and OracleJDK 8u181. 

## Travis CI JDK

A notable deficiency of this setup in combination with the use of Travis CI is that OracleJDK 8 cannot be used with Travis CI, and even if it could, it is unlikely the specific version 8u181 could be selected.  For now, Travis CI is setup to build the war with OpenJDK 8.  Presumably, this should work fine on any application server, at least until it doesn't (the issues on this page serving as an example).