## Perform setup

Conservatively collect information (e.g., subdomains, email addresses, IPv4/IPv6 addresses, or IPv4/IPv6 address 
ownerships) about second-level domains using whois, theharvester, sublist3r, etc.

Before we start:
1. We re-initialize the KIS database
2. We specify a workspace `$ws` (e.g., `ws=osint`)
3. We specify the list of public second-level domains `$domains` as well as their sub-level domains `$hostnames` to be
investigated (e.g., `domains=megacorpone.com` and `hostnames=www.megacorpone.com`). Refer to the wiki page
[Scoping in KIS](Scoping-in-KIS#b-host-names) for more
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

## Perform initial collection

Now, we perform the actual semi-passive sub-domain gathering. For more information about the selected collectors,
refer to the wiki page [KIS Collectors](KIS-Collectors).

```bash
docker exec -it kaliintelsuite kiscollect -w $ws --debug --awsslurp --builtwith --censysdomain \
--certspotter --crtshdomain --dnsamasspassive --dnscrobatdomain --dnscrobattld --dnshostpublic \
--dnsspf --dnssublist3r --haveibeenbreach --haveibeenpaste --hostio --hunter --securitytrails --theharvester \
--virustotal --whoisdomain --whoishost --autostart
```

## Review collected data

After the collection, we review the collected data to identify additional second-level domains, IPv4/IPv6 networks
as well as company names based on which, we are able to continue our intelligence gathering.

### Search for additional in-scope second-level domains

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


### Search for in-scope IPv4/IPv6 network ranges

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


### Search for in-scope company names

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

## Continue collection

Based on the newly added in-scope information, KIS is able to identify additional host names, networks etc.

```bash
docker exec -it kaliintelsuite kiscollect -w $ws --debug --awsslurp --builtwith --censysdomain \
--certspotter --crtshcompany --crtshdomain --dnsamasspassive --dnscrobatdomain --dnscrobatreversehost \
--dnscrobatreversenetwork --dnscrobattld --dnshostpublic --dnsreverselookup --dnsspf --dnssublist3r \
--haveibeenbreach --haveibeenpaste --hostio --hunter --reversewhois --securitytrails --shodanhost --shodannetwork \
--theharvester --virustotal --whoisdomain --whoishost --autostart
```

### Continue reviewing collected data

After the second collection iteration, we continue our review process by repeating the steps of the previous review.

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
