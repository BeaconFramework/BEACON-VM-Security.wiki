# Introduction

FCOExecutable is a runnable JAR file which is used for sending VM information to the VulnerabilityScanner listener.  A config file named "FCOExecutable.properties" should be included in the same directory as the FCOExecutable JAR.

# Requirements

Java 7 JRE

# Usage

The JAR file supports a variables number of arguments.  The first three arguments must always be:

**VM UUID** (The UUID of the VM given by the platform)

**VM IP** (The I.P address of the VM to be scanned)

**Email Address** (The email address which will receive the generated Vulnerability Report)

Additional arguments given as the 4th and 5th argument are also supported:

**Username** (The username used to log into the VM)

**Password** (The password used to log into the VM)

Additionally, if an SSH Key has been set up in the VulnerabilityScanner config file for the platform on which the current VM resides, the password 'useSSHkey' will prompt the VulnerabilityScanner to use the configured SSH Key.

In order to verify the SSH credentials before passing them to the VulnerabilityScanner listener, this JAR will attempt to establish an SSH connection to the given VM I.P using the supplied username/password (if given as arguments).  If these credentials fail, then a only the first three arguments (VM UUID, VM I.P and email address) will be sent to the VulnerabilityScanner listener.

# Config

Inside the FCOExecutable.properties file, two properties can be configured.

**scannerIP** (The I.P in which the VM details will be sent to by the FCOExecutable)

**port** (The port which the FCOExecutable will send the details to on the scannerIP)

By default, the following ports are configured for each supported platform.

**8341** FCO

**8342** Openstack

**8343** Open Nebula

**8344** AWS