This section describes common use cases for all KIS commands.

# kismanage

This script allows:
  - setting up and testing KIS
  - managing the database (re-creation, creating backups, restoring backups, etc.)
  - creating workspaces, networks, host names, emails, companies, etc.
  - importing Nmap, Nessus, and Masscan scan results
  - defining the scope

## Initialize the database for the first time

```bash
docker exec -it kaliintelsuite kismanage database --init
```

## Database backup and restore

Create a backup of the entire KIS database and store it in file $backup

```bash
docker exec -t kaliinteldb pg_dumpall -c -U kis > $backup
```

Restore the previously created KIS database from file $backup.

```bash
# first, drop the current database
docker exec -it kaliintelsuite kismanage database --drop

# restore the database backup
cat $backup | docker exec -i kaliinteldb psql -U kis -d kis
```

## Run SQL command in the KIS database

```bash
docker exec -i kaliinteldb psql -U kis -d kis -c "SELECT * FROM version;"
```

## Empty the database for a new project

```bash
docker exec -it kaliintelsuite kismanage database --drop --init
```

## Obtain list of existing workspaces

```bash
docker exec -it kaliintelsuite kismanage -l
```

## Create a new workspace

```bash
ws=
docker exec -it kaliintelsuite kismanage workspace --add $ws
```

## Define the engagement's scope

Refer to the wiki page [Scoping in KIS](https://github.com/chopicalqui/KaliIntelligenceSuite/wiki/Scoping-in-KIS#scope-types)
for some practical examples.

## Import scan results into KIS

### Nmap
1. Copy Nmap scan results to the Docker container volume and import nmap scan results into workspace $ws:

   ```bash
   # Create a directory for your current engagement
   sudo mkdir /var/lib/docker/volumes/kaliintelsuite_kis_data/_data/scan1

   # Copy the XML output file of Nmap to the newly created engagement directory
   sudo cp nmap-tcp.xml /var/lib/docker/volumes/kaliintelsuite_kis_data/_data/scan1
   ```

    If you are working on Microsoft Windows, then you have to replace the above path by:

   ```bash
   \\wsl$\docker-desktop-data\version-pack-data\community\docker\volumes\kaliintelsuite_kis_data\_data\scan1
   ```

2. Import the Nmap scan results into KIS

   ```bash
   docker exec -it kaliintelsuite kismanage scan -w $ws --nmap /kis/scan1/nmap-tcp.xml
   ```


# kiscollect

This script implements a commandline interface to collect the intelligence.

## Semi-passive hostname gathering

### Perform setup

Conservatively collect information (e.g., subdomains, email addresses, IPv4/IPv6 addresses, or IPv4/IPv6 address 
ownerships) about second-level domains using whois, theharvester, sublist3r, etc.

Before we start:
1. We re-initialize the KIS database
2. We specify a workspace `$ws` (e.g., `ws=osint`)
3. We specify the list of public second-level domains `$domains` as well as their sub-level domains `$hostnames` to be
investigated (e.g., domains=megacorpone.com and hostnames=www.megacorpone.com). Refer to the wiki page
[Scoping in KIS](https://github.com/chopicalqui/KaliIntelligenceSuite/wiki/Scoping-in-KIS#b-host-names) for more
information.

```bash
# initialize new database
docker exec -t kaliintelsuite kismanage database --drop --init

# create a new workspace $ws
docker exec -it kaliintelsuite kismanage workspace --add $ws

# add the second-level domains $domains to workspace $ws and set the scope to all (default)
docker exec -it kaliintelsuite kismanage domain -w $ws --add $domains

# add new host names to workspace $ws. thereby, all sub-level domains of $domains become automatically
# in scope due to the second-level domains' scope type all
docker exec -it kaliintelsuite kismanage hostname -w $ws --add $domains $hostnames
```

### Perform initial collection

Now, we perform the actual semi-passive sub-domain gathering. For more information about the selected collectors,
refer to the wiki page [KIS Collectors](https://github.com/chopicalqui/KaliIntelligenceSuite/wiki/KIS-Collectors).

```bash
docker exec -it kaliintelsuite kiscollect -w $ws --debug --awsslurp --builtwith --censysdomain \
--certspotter --crtshdomain --dnsamasspassive --dnscrobatdomain --dnscrobattld --dnshostpublic \
--dnsspf --dnssublist3r --haveibeenbreach --haveibeenpaste --hostio --hunter --securitytrails --theharvester \
--virustotal --whoisdomain --whoishost --autostart
```

### Review collected data

After the collection, we review the collected data to identify additional second-level domains, IPv4/IPv6 networks
as well as company names based on which, we are able to continue our intelligence gathering.

#### Search for additional in-scope second-level domains

Review the collected domain information and eventually add additional second-level domains and sub-domains to the
engagement's scope:

```bash
# perform a review of the collected data using kisreport
docker exec -it kaliintelsuite bash
(.venv) kis_shell> ws=
(.venv) kis_shell> kisreport domain -w $ws --csv --scope outside | csvcut -c "Second-Level Domain (SLD)","Scope (SLD)","Companies (SLD)" | \
csvsort -c "Second-Level Domain (SLD)" | csvlook
[...]
(.venv) kis_shell> exit

# add newly identified second-level domains and their sub-level domains in scope
domains=
docker exec -it kaliintelsuite kismanage domain -w $ws -s {all,strict} $domains
hostnames=
docker exec -it kaliintelsuite kismanage hostname -w $ws --add $domains $hostnames
```

Search whois entries of out-of-scope domains for company information (e.g., email address, name servers, phone numbers)
that indicate that second-level domains belong to the engagement target. If they do, then we add them to the current
engagement scope:

```bash
# search for information in the collected whois data using $name, $phone, $nameserver information
docker exec -it kaliintelsuite bash
(.venv) kis_shell> ws=
(.venv) kis_shell> name=
(.venv) kis_shell> phone=
(.venv) kis_shell> nameserver=
(.venv) kis_shell> kisreport domain -w $ws --igrep "(($name)|($phone)|($nameserver))" -I whoisdomain --scope outside | csvlook
[...]
(.venv) kis_shell> exit

# add newly identified second-level domains and their sub-level domains in scope
domains=
docker exec -it kaliintelsuite kismanage domain -w $ws -s {all,strict} $domains
hostnames=
docker exec -it kaliintelsuite kismanage hostname -w $ws --add $domains $hostnames
```


#### Search for in-scope IPv4/IPv6 network ranges

Review the collected network information and eventually add newly identified IPv4/IPv6 network ranges to the
engagement's scope:

```bash
# review collected network information and eventually add networks in scope
docker exec -it kaliintelsuite bash
(.venv) kis_shell> kisreport network -w $ws --csv | csvlook
[...]
(.venv) kis_shell> exit

# add newly identified networks in scope
networks=
docker exec -it kaliintelsuite kismanage network -w $ws -s {all,strict} $networks
```

Search whois entries of out-of-scope IPv4/IPv6 networks for company information (e.g., email address, name servers,
phone numbers) that indicate that IPv4/IPv6 networks belong to the engagement target. If they do, then we add them to
the current engagement scope:

```bash
# search for information in the collected whois data using $name, $phone, $nameserver information
docker exec -it kaliintelsuite bash
(.venv) kis_shell> name=
(.venv) kis_shell> phone=
(.venv) kis_shell> nameserver=
(.venv) kis_shell> kisreport network -w $ws --igrep "(($name)|($phone)|($nameserver))" -I whoisnetwork --scope outside | csvlook
[...]
(.venv) kis_shell> exit

# add newly identified networks in scope
networks=
docker exec -it kaliintelsuite kismanage network -w $ws -s {all,strict} $networks
```


#### Search for in-scope company names

Review collected company information and eventually add companies in scope. Afterwards, KIS can use the in-scope
company names to search crt.sh for certificate information for example:

```bash
# review collected company information and eventually add companies in scope
(.venv) kis_shell> kisreport company -w $ws --csv | csvlook
[...]
(.venv) kis_shell> exit

# add newly identified companies in scope
companies=
docker exec -it kaliintelsuite kismanage company -w $ws -s within $companies
```

### Continue collection

Based on the newly added in-scope information, KIS is able to identify additional host names, networks etc.

```bash
docker exec -it kaliintelsuite kiscollect -w $ws --debug --awsslurp --builtwith --censysdomain \
--certspotter --crtshcompany --crtshdomain --dnsamasspassive --dnscrobatdomain --dnscrobatreversehost \
--dnscrobatreversenetwork --dnscrobattld --dnshostpublic --dnsreverselookup --dnsspf --dnssublist3r \
--haveibeenbreach --haveibeenpaste --hostio --hunter --reversewhois --securitytrails --shodanhost --shodannetwork \
--theharvester --virustotal --whoisdomain --whoishost --autostart
```

#### Continue reviewing collected data

After the second collection interation, we continue our review process by repeating the steps of the previous review.

In addition, we can run the following command to obtain a list of all in-scope company names and review the items in
column "Owns" and "Owns Scope". If column "Owns Scope" is not "all", then we might want to add the respective item in
"Owns" in scope as well as it belongs to an in-scope company.

```bash
# review collected company information to identify out-of-scope items that belong to in-scope companies
docker exec -it kaliintelsuite bash
(.venv) kis_shell> ws=
(.venv) kis_shell> kisreport company -w $ws --csv --scope within | csvlook
[...]
(.venv) kis_shell> exit
```

Finally, we might want to continue this collection/review process several times until we identify no additional
intelligence.


## Active intel gathering

### Perform setup

This use case applies to internal and external penetration tests. The use cases:
- Checks services for default credentials using Hydra or Changeme
- Checks access to file sharing services (e.g., NFS and SMB) using smbclient or showmount
- Check web applications using tools like Gobuster, Nikto, Davtest or Burp Suite Professional
- Obtain TLS information using Sslscan, Sslyze, and Nmap
- Performs vhost enumerations

The collection is performed on previously executed Nmap scans and a list of in-scope IPv4/IPv6 networks/addresses.

Before we start:
1. We re-initialize the KIS database
2. We specify a workspace `$ws` (e.g., `ws=pentest`)
3. We specify the list of networks `$networks` to be investigated (e.g., `networks=192.168.0.0/24`, 
`networks=192.168.1.0/24 192.168.1.0/24`, `networks=192.168.0.1`, or `networks=192.168.0.1 192.168.0.2`). Refer to the 
wiki page [Scoping in KIS](https://github.com/chopicalqui/KaliIntelligenceSuite/wiki/Scoping-in-KIS#a-ipv4ipv6-networks-and-addresses)
for more information.
4. We specify the paths to the nmap XML files 
(e.g., `nmap_paths=/kis/scan1/nmap.xml /kis/scan2/nmap.xml` or `nmap_paths=/kis/scan1/nmap-tcp-all.xml 
/kis/scan1/nmap-udp-top100.xml`). Importing Nmap scan result into KIS is specified in section
[kismanage](https://github.com/chopicalqui/KaliIntelligenceSuite/wiki/KIS-Use-Cases#kismanage).

```bash
# initialize new database
docker exec -t kaliintelsuite kismanage database --drop --init

# create a new workspace $ws
docker exec -it kaliintelsuite kismanage workspace --add $ws

# add the networks $networks to workspace $ws and set the scope to all (default)
docker exec -it kaliintelsuite kismanage network -w $ws --add $networks

# import nmap scan results into KIS
docker exec -it kaliintelsuite kismanage scan -w $ws --nmap $nmap_paths

# add new host names to workspace $ws. thereby, all sub-level domains of $domains become automatically
# in scope due to the second-level domains' scope type all
docker exec -it kaliintelsuite kismanage hostname -w $ws --add $domains $hostnames
```

Note: If we also want to incorporate second-level domains and their sub-domains into the penetration test, then we
might want to start with the use case
[Semi-passive hostname gathering](https://github.com/chopicalqui/KaliIntelligenceSuite/wiki/KIS-Use-Cases#semi-passive-hostname-gathering)
described above.


### Perform initial collection

Now, we perform the actual active intelligence collection. For more information about the selected collectors, refer to
the wiki page [KIS Collectors](https://github.com/chopicalqui/KaliIntelligenceSuite/wiki/KIS-Collectors).

```bash
docker exec -it kaliintelsuite kiscollect -w $ws --debug --strict -t5 --anyservicenmap --certnmap \
--dnsaxfrdomain --dnsaxfrservice --dnsnmap --finger --ftpfilelist --ftphydra --ftpnmap --httpchangeme \
--httpdavtest --httpgobuster --httpgobustersmart --httphydra --httpkiterunner --httpmsfrobotstxt --httpnikto \
--httpnmap --httpntlmnmap --httpwhatweb --ikescan --imapnmap --ipmi --ldapnmap --ldapsearch --msrpcenum --mssqlhydra \
--mssqlnmap --mysqlhydra --mysqlnmap --nbtscan --nfsnmap --ntpq --onesixtyone --oraclesidguess --pgsqlhydra \
--pop3nmap --rdpnmap --rpcclient --rpcinfo --rpcnmap --showmount --smbclient --smbcme --smbfilelist --smbmap \
--smbnmap --smtpnmap --snmpcheck --snmphydra --snmpnmap --snmpwalk --sshchangeme --sshnmap --sslscan --sslyze \
--tlsnmap --telnetnmap --tftpnmap --vncnmap --x11nmap --httpburpsuitepro --autostart
```


### Review collected data

After the collection, we review collected domain information (obtained via certificate scrapping using collectors,
certnmap, sslyze and sslscan) and if applicable, add them in scope:

```bash
# perform a review of the collected data using kisreport
docker exec -it kaliintelsuite bash
(.venv) kis_shell> ws=
(.venv) kis_shell> kisreport domain -w $ws --csv --scope outside | csvcut -c "Second-Level Domain (SLD)","Scope (SLD)","Companies (SLD)" | \
csvsort -c "Second-Level Domain (SLD)" | csvlook
[...]
(.venv) kis_shell> exit


# add newly identified second-level domains and their sub-level domains in scope
domains=
docker exec -it kaliintelsuite kismanage domain -w $ws -s {all,strict} $domains
hostnames=
docker exec -it kaliintelsuite kismanage hostname -w $ws --add $domains $hostnames
```


### Continue collection

#### Inteligence collection from vhosts
Based on the newly added in-scope information, we might also collect intelligence from vhosts using kiscollect's
`--vhost` argument:

```bash
docker exec -it kaliintelsuite kiscollect -w $ws --debug --strict -t5 --anyservicenmap --certnmap \
--certopenssl --dnsaxfrdomain --dnsaxfrservice --dnsnmap --finger --ftpfilelist --ftphydra --ftpnmap --httpchangeme \
--httpdavtest --httpgobuster --httpgobustersmart --httphydra --httpkiterunner --httpmsfrobotstxt --httpnikto \
--httpnmap --httpntlmnmap --httpwhatweb --ikescan --imapnmap --ipmi --ldapnmap --ldapsearch --msrpcenum --mssqlhydra \
--mssqlnmap --mysqlhydra --mysqlnmap --nbtscan --nfsnmap --ntpq --onesixtyone --oraclesidguess --pgsqlhydra \
--pop3nmap --rdpnmap --rpcclient --rpcinfo --rpcnmap --showmount --smbclient --smbcme --smbfilelist --smbmap \
--smbnmap --smtpnmap --snmpcheck --snmphydra --snmpnmap --snmpwalk --sshchangeme --sshnmap --sslscan --sslyze \
--tlsnmap --telnetnmap --tftpnmap --vncnmap --x11nmap --httpburpsuitepro --vhost domain --tld --autostart
```

#### Creating screenshots with Aquatone

We might also want to create screenshots using aquatone:

```bash
docker exec -it kaliintelsuite bash
(.venv) kis_shell> ws=
(.venv) kis_shell> kisreport path -w $ws --scope within --type http --csv | csvcut -c "Full Path" | grep -v "Full Path" | aquatone -out /kis/aquatone
[...]
(.venv) kis_shell> exit
```

After Aquatone is complete, we copy newly created screenshots form the docker volume:
```bash
mv /var/lib/docker/volumes/kaliintelsuite_kis_data/_data/aquatone .
```

If we are working on Microsoft Windows, then we have to replace the above path by:
```bash
\\wsl$\docker-desktop-data\version-pack-data\community\docker\volumes\kaliintelsuite_kis_data\_data\aquatone
```

## Additional active intel collection

In addition, to the first two `kiscollect` use cases, the following commands can be executed on in-scope domains:

```bash
# perform active DNS enumerations (including zone transfer testing) on in-scope second-level domains. note that we
# might want to specify a specific DNS server to test for DNS zone transfers
dns_server=
docker exec -it kaliintelsuite kiscollect -w $ws --debug --strict -t5 --dnsamassactive --dnsaxfr \
--dnsdkim --dnsdmarc --dnsenum --dnsgobuster --dnshostpublic --dnsrecon --dnstakeover --httpsqlmap --smtpuserenum \
--vhostgobuster --dnshostpublic --dns-server $dns_server --autostart
```

In addition, we might want to find additional domains using dnsgen and massdns:

```bash
docker exec -it kaliintelsuite bash
(.venv) kis_shell> ws=
(.venv) kis_shell> kisreport domain -w $ws --csv --scope within | csvcut -c "Host Name (HN)" | sort -u | dnsgen - | \
massdns -r /opt/lazydns/resolvers.txt -c 5 -t A -o S --flush 2> /dev/null
[...]
(.venv) kis_shell> exit
```

At the end of use case, we do a final DNS lookup to ensure that all collected host names are resolved. This ensures
that the data is complete for the final report.

```bash
docker exec -it kaliintelsuite kiscollect -w $ws --debug --strict -t5 --dnshostpublic --autostart
```

Finally, we might want to re-run the entire process to collect further information.


# kisreport

This script allows the analysis of the collected data via various filtering options. Supported report formats are:
  - Character-separated values (CSV): Export of the collected intelligence in the structured CSV format. This allows
  further processing via tools like grep, csvcut, or Aquatone
  - Microsoft Excel: Export of all collected intelligence into a Microsoft Excel file.
  - Text: Export of the collected raw text intelligence (e.g., text output of tool Nikto).
  - Raw: Export of additionally collected files like JSON objects from APIs like Shodan.io, or certificate files.


## Export to Microsoft Excel

`kisreport` provides CSV reports for second-level domains, host names, networks, services, companies, credentials,
certificate information, etc. Some of these CSV reports are already shown on the wiki page
[Scoping in KIS](https://github.com/chopicalqui/KaliIntelligenceSuite/wiki/Scoping-in-KIS#scope-types). Nevertheless,
the best way of obtaining all structured CSV reports is exporting them into a Microsoft Excel file by using the
following command:

```bash
# export all structured information of all workspaces to the excel file kis-scan-results.xlsx
docker exec -it kaliintelsuite kisreport excel /kis/kis-scan-results.xlsx
```

Afterwards, we copy the Excel file from the Docker volume to the local file system:
```bash
mv /var/lib/docker/volumes/kaliintelsuite_kis_data/_data/kis-scan-results.xlsx .
```

If we are working on Microsoft Windows, then we have to replace the above path by:
```bash
\\wsl$\docker-desktop-data\version-pack-data\community\docker\volumes\kaliintelsuite_kis_data\_data\scan1
```


## Obtain raw outputs of executed commands

### Obtain raw output from all executed commands

The following `kisreport` command prints the raw outputs of all executed commands:

```bash
docker exec -it kaliintelsuite bash
(.venv) kis_shell> ws=
(.venv) kis_shell> kisreport command -w $ws --text | less -R
[...]
(.venv) kis_shell> exit
```


### Obtain raw output from a specific command

The following `kisreport` command prints all raw outputs of collector `httpnikto`:

```bash
docker exec -it kaliintelsuite bash
(.venv) kis_shell> ws=
(.venv) kis_shell> kisreport command -w $ws --text -I httpnikto | less -R
[...]
(.venv) kis_shell> exit
```


### Obtain all raw outputs from all commands executed on IP addresses

The following command prints the command outputs from all commands executed on all IP addresses:

```bash
docker exec -it kaliintelsuite bash
(.venv) kis_shell> ws=
(.venv) kis_shell> kisreport host -w $ws --text | less -R
[...]
(.venv) kis_shell> exit
```

The following command prints the command outputs from all commands executed on the IP addresses $ips:

```bash
docker exec -it kaliintelsuite bash
(.venv) kis_shell> ws=
(.venv) kis_shell> ips=
(.venv) kis_shell> kisreport host -w $ws --text --filter +$ips | less -R
[...]
(.venv) kis_shell> exit
```

## Export raw files

Some of the commands executed by KIS provide the possibility to store information in a structured manner in XML, JSON,
PEM files. KIS stores this information after the successful execution together with the command's stdout andd stderr
output in the database. If we want to access these files, then we can use `kisreport` to export them to the file system.

### Export certificates

The following command exports the certificates collected by the collector `certnmap` of IP address `$ip` to the
directory `/kis/certs`:

```bash
ws=
docker exec -it kaliintelsuite kisreport file -w $ws --type certificate -o /kis/certs -I certnmap --filter +$ip
```

Afterwards, we copy the certificates from the Docker volume to the local file system:
```bash
mv /var/lib/docker/volumes/kaliintelsuite_kis_data/_data/certs .
```

If we are working on Microsoft Windows, then we have to replace the above path by:
```bash
\\wsl$\docker-desktop-data\version-pack-data\community\docker\volumes\kaliintelsuite_kis_data\_data\certs
```


### Export Nmap XML scan results

The following command exports the Nmap scan result XML files generated by the collectors `certnmap` and
`anyservicenmap` of IP address `$ip` to the directory `/kis/results`:

```bash
ws=
docker exec -it kaliintelsuite kisreport file -w $ws --type xml -o /kis/results -I certnmap anyservicenmap --filter +$ip
```

Afterwards, we copy the certificates from the Docker volume to the local file system:
```bash
mv /var/lib/docker/volumes/kaliintelsuite_kis_data/_data/results .
```

If we are working on Microsoft Windows, then we have to replace the above path by:
```bash
\\wsl$\docker-desktop-data\version-pack-data\community\docker\volumes\kaliintelsuite_kis_data\_data\results
```
