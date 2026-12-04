# aws-rds-oracle-mysql-ee-5.7-cis-baseline

InSpec profile with tests mapped to the [CIS Oracle MySQL Enterprise Edition 5.7 Benchmark](https://www.cisecurity.org/cis-benchmarks/). Note that the execution of this profile does not constitute a formal validation of any software system against any CIS Benchmark; for full validation, use [CIS SecureSuite](https://www.cisecurity.org/cis-securesuite).

## Getting Started  
It is intended and recommended that InSpec run this profile from a __"runner"__ host (such as a DevOps orchestration server, an administrative management system, or a developer's workstation/laptop) against the target remotely.

The latest versions and installation options are available at the [InSpec](http://inspec.io/) site.

### MySQL client setup

To run the MySQL profile against an AWS RDS Instance, CINC-auditor expects the mysql client to be readily available on the same runner system it is installed on.
 
For example, to install the mysql client on a Linux runner host:
```
sudo yum install mysql
```
To confirm successful install of mysql:
```
which mysql
```
> sample output:  _/usr/bin/mysql_
```
mysql –version
```		
> sample output:  *mysql  Ver 15.1 Distrib 5.5.68-MariaDB, for Linux (x86_64) using readline 5.1*

Test mysql connectivity to your instance from your runner host:
```
mysql -u <master user> -p<password>  -h <endpoint>.amazonaws.com -P 3306
```		
> sample output:
>  *Welcome to the MariaDB monitor.  Commands end with ; or \g.*
>  *Your MySQL connection id is 7536*
>  *Server version: 5.6.41 Source distribution*
>
>  *Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.*
>
>  *Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.*
>
>  *MySQL [(none)]
>  *quit*
>  *Bye*

For installation of mysql client on other operating systems for your runner host, visit https://www.mysql.com/
  
## Tailoring to Your Environment
The following inputs must be configured in an inputs ".yml" file for the profile to run correctly for your specific environment. More information about InSpec inputs can be found in the [InSpec Profile Documentation](https://www.inspec.io/docs/reference/profiles/).

```yaml
# List of MySQL administrative users
mysql_administrative_users: []

# List of MySQL database users
mysql_users: []

# Username for MySQL DB Server
user: ''

# Password for MySQL DB Server
password: ''

# Hostname of MySQL DB Server
host: ''
```

## Note

It is assumed that the password complexity plugin: validate_password.so is installed, otherwise control 7.6 will fail

# Running This Baseline Directly from Github

```
# How to run
inspec exec https://github.com/mitre/aws-rds-oracle-mysql-ee-5.7-cis-baseline/archive/master.tar.gz --input-file=<path_to_your_inputs_file/name_of_your_inputs_file.yml> --reporter=cli json:<path_to_your_output_file/name_of_your_output_file.json>
```

### Different Run Options

  [Full exec options](https://docs.chef.io/inspec/cli/#options-3)

## Running This Baseline from a local Archive copy 

If your runner is not always expected to have direct access to GitHub, use the following steps to create an archive bundle of this baseline and all of its dependent tests:

(Git is required to clone the InSpec profile using the instructions below. Git can be downloaded from the [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) site.)

When the __"runner"__ host uses this profile baseline for the first time, follow these steps: 

```
mkdir profiles
cd profiles
git clone https://github.com/mitre/aws-rds-oracle-mysql-ee-5.7-cis-baseline
inspec archive aws-rds-oracle-mysql-ee-5.7-cis-baseline
inspec exec <name of generated archive> --input-file=<path_to_your_inputs_file/name_of_your_inputs_file.yml> --reporter=cli json:<path_to_your_output_file/name_of_your_output_file.json>
```
For every successive run, follow these steps to always have the latest version of this baseline:

```
cd aws-rds-oracle-mysql-ee-5.7-cis-baseline
git pull
cd ..
inspec archive aws-rds-oracle-mysql-ee-5.7-cis-baseline --overwrite
inspec exec <name of generated archive> --input-file=<path_to_your_inputs_file/name_of_your_inputs_file.yml> --reporter=cli json:<path_to_your_output_file/name_of_your_output_file.json>
```

## Viewing the JSON Results

The JSON results output file can be loaded into __[heimdall-lite](https://heimdall-lite.mitre.org/)__ for a user-interactive, graphical view of the InSpec results. 

The JSON InSpec results file may also be loaded into a __[full heimdall server](https://github.com/mitre/heimdall)__, allowing for additional functionality such as to store and compare multiple profile runs.

## Authors
* Alicia Sturtevant - [asturtevant](https://github.com/asturtevant)

## Special Thanks 
* Mohamed El-Sharkawi - [HackerShark](https://github.com/HackerShark)
* Shivani Karikar - [karikarshivani](https://github.com/karikarshivani)

## Contributing and Getting Help
To report a bug or feature request, please open an [issue](https://github.com/mitre/aws-rds-oracle-mysql-ee-5.7-cis-baseline/issues/new).

### NOTICE  

© 2018-2020 The MITRE Corporation.

Approved for Public Release; Distribution Unlimited. Case Number 18-3678.

## NOTICE  

MITRE hereby grants express written permission to use, reproduce, distribute, modify, and otherwise leverage this software to the extent permitted by the licensed terms provided in the [LICENSE.md](../LICENSE.md) file included with this project.

### NOTICE  

This software was produced for the U. S. Government under Contract Number HHSM-500-2012-00008I, and is subject to Federal Acquisition Regulation Clause 52.227-14, Rights in Data-General.  

No other use other than that granted to the U. S. Government, or to those acting on behalf of the U. S. Government under that Clause is authorized without the express written permission of The MITRE Corporation. 

For further information, please contact The MITRE Corporation, Contracts Management Office, 7515 Colshire Drive, McLean, VA  22102-7539, (703) 983-6000.  

### NOTICE  

CIS Benchmarks are published by the Center for Internet Security (CIS), see: https://www.cisecurity.org/cis-benchmarks/.   
