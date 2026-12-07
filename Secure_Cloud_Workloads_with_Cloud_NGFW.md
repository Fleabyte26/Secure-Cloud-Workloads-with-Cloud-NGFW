# Secure Cloud Workloads with Cloud NGFW

Six checkpoints: one each in Tasks 1, 3 and 4, two in Task 2, and one in Task 5 that needs all three tagged rules. Everything is done from Cloud Shell. The traffic tests at the end are not scored.

## Known lab traps/bugs (read first)

1. The names can change per lab instance. The lab text here uses the prefix gcc (gcc-vpc-tag, gcc-vpc-client, gcc-fw-policy), but the lab's own Task 1 has a line saying the prefix is one of gcc, ngfw or cymbal. Look at Task 2 on your lab page: the Tag name it shows gives your prefix. Setup assumes gcc; if yours is different, change it right after Setup as described there. A wrong prefix = every check scores 0.
2. The lab's Task 1 export lines are not needed here. Setup saves the values to files instead, so nothing is lost if Cloud Shell reconnects.
3. Binding the Tag right after creating it can fail with a not-found or permission error for a few seconds. Wait 20 seconds and run that block again.
4. Priorities are checked: 2000 for the SSH rule, 4000, 5000 and 6000 for the three tagged rules. The last check passes only when all three exist.
5. The lab tests with a 2 second timeout. That is tight: a slow site can time out on ngfw-vm2 even though nothing blocks it. The test blocks here allow 5 seconds.
6. New rules take up to a minute to apply. If ngfw-vm1 can still reach a blocked site, wait a minute and test again.
7. If a block fails with a permission error that names your student account, do that one step in the Console with the lab's own steps for it, then continue here with the next block.
8. The checker lags. If a check fails, wait 30-60 seconds and click again.

## Setup

```bash
gcloud config get-value project > ~/project
gcloud compute instances list --filter="name=ngfw-vm1" --format="value(zone.basename())" > ~/zone
gcloud compute instances list --filter="name=ngfw-vm2" --format="value(zone.basename())" > ~/zone2
gcloud compute instances list --filter="name=ngfw-vm1" --format="value(id)" > ~/vm1id
gcloud compute instances list --filter="name=ngfw-vm1" --format="value(networkInterfaces[0].network.basename())" > ~/net
echo "gcc" > ~/prefix
gcloud compute instances list --format="table(name,zone.basename(),networkInterfaces[0].network.basename(),status)"
head ~/project ~/zone ~/zone2 ~/vm1id ~/net ~/prefix
```

You should see ngfw-vm1 and ngfw-vm2 RUNNING on ngfw-vpc, then your project ID, the two zones, a long number (the ID of ngfw-vm1), the network name and the prefix gcc. None may be empty.

Now compare the prefix with your lab page (trap 1). If Task 2 there says gcc-vpc-tag, continue. If it says ngfw-vpc-tag or cymbal-vpc-tag, run one line to change it before going on: `echo "ngfw" > ~/prefix` or `echo "cymbal" > ~/prefix`.

## Task 1. Enable the Network Security API

```bash
gcloud services enable networksecurity.googleapis.com
gcloud services list --enabled --filter="config.name=networksecurity.googleapis.com" --format="value(config.name)"
```

You should see networksecurity.googleapis.com.

Check my progress: Enable API

## Task 2. Tag key, value and binding

Block 1 - the Tag key (for use with Cloud NGFW, on the lab network) and its value:

```bash
gcloud resource-manager tags keys create `cat ~/prefix`-vpc-tag --parent=projects/`cat ~/project` --purpose=GCE_FIREWALL --purpose-data=network=`cat ~/project`/`cat ~/net`
gcloud resource-manager tags values create `cat ~/prefix`-vpc-client --parent=`cat ~/project`/`cat ~/prefix`-vpc-tag
gcloud resource-manager tags keys list --parent=projects/`cat ~/project` --format="table(shortName,purpose)"
gcloud resource-manager tags values list --parent=`cat ~/project`/`cat ~/prefix`-vpc-tag --format="table(shortName,namespacedName)"
```

You should see the key ending in -vpc-tag with purpose GCE_FIREWALL, and the value ending in -vpc-client.

Check my progress: Create a project-level Tag

Block 2 - bind the Tag value to ngfw-vm1:

```bash
gcloud resource-manager tags bindings create --location=`cat ~/zone` --tag-value=`cat ~/project`/`cat ~/prefix`-vpc-tag/`cat ~/prefix`-vpc-client --parent=//compute.googleapis.com/projects/`cat ~/project`/zones/`cat ~/zone`/instances/`cat ~/vm1id`
gcloud resource-manager tags bindings list --location=`cat ~/zone` --parent=//compute.googleapis.com/projects/`cat ~/project`/zones/`cat ~/zone`/instances/`cat ~/vm1id` --format="value(tagValue)"
```

You should see one line starting with tagValues/ followed by a number. If the first command fails, see trap 3.

Check my progress: Bind the tag to the VM instance

## Task 3. Global network firewall policy

```bash
gcloud compute network-firewall-policies create `cat ~/prefix`-fw-policy --global --description="Cloud NGFW Essentials"
gcloud compute network-firewall-policies associations create --firewall-policy=`cat ~/prefix`-fw-policy --network=`cat ~/net` --name=`cat ~/prefix`-fw-policy-association --global-firewall-policy
gcloud compute network-firewall-policies describe `cat ~/prefix`-fw-policy --global --format="value(name,description,associations[].attachmentTarget.basename())"
```

You should see the policy name, Cloud NGFW Essentials, and ngfw-vpc.

Check my progress: Create a global network firewall policy

## Task 4. SSH rule, not scoped with a Tag

```bash
gcloud compute network-firewall-policies rules create 2000 --firewall-policy=`cat ~/prefix`-fw-policy --global-firewall-policy --direction=INGRESS --action=allow --src-ip-ranges=35.235.240.0/20 --layer4-configs=tcp:22 --description="allow ssh traffic from identity-aware-proxy ranges"
gcloud compute network-firewall-policies rules describe 2000 --firewall-policy=`cat ~/prefix`-fw-policy --global-firewall-policy --format="value(priority,direction,action,match.srcIpRanges.list())"
```

You should see 2000, INGRESS, allow and 35.235.240.0/20.

Check my progress: Create an NGFW Essential Rule

## Task 5. Three rules scoped with the Tag

```bash
gcloud compute network-firewall-policies rules create 4000 --firewall-policy=`cat ~/prefix`-fw-policy --global-firewall-policy --direction=EGRESS --action=deny --dest-region-codes=PL,IT --layer4-configs=all --target-secure-tags=`cat ~/project`/`cat ~/prefix`-vpc-tag/`cat ~/prefix`-vpc-client --enable-logging --description="block egress traffic to Poland and Italy"
gcloud compute network-firewall-policies rules create 5000 --firewall-policy=`cat ~/prefix`-fw-policy --global-firewall-policy --direction=EGRESS --action=deny --dest-threat-intelligence=iplist-search-engines-crawlers --layer4-configs=all --target-secure-tags=`cat ~/project`/`cat ~/prefix`-vpc-tag/`cat ~/prefix`-vpc-client --enable-logging --description="block egress traffic to search engine crawlers"
gcloud compute network-firewall-policies rules create 6000 --firewall-policy=`cat ~/prefix`-fw-policy --global-firewall-policy --direction=EGRESS --action=deny --dest-fqdns=www.example.com --layer4-configs=all --target-secure-tags=`cat ~/project`/`cat ~/prefix`-vpc-tag/`cat ~/prefix`-vpc-client --enable-logging --description="block egress traffic to specific FQDN www.example.com"
gcloud compute network-firewall-policies describe `cat ~/prefix`-fw-policy --global --format="table(rules[].priority,rules[].direction,rules[].action,rules[].description)"
```

You should see four rules of your own: 2000 INGRESS allow, and 4000, 5000 and 6000 EGRESS deny, each with its description. Rules with very high priority numbers at the bottom are the built-in defaults.

Check my progress: Create an NGFW Essential Rule scoped with Tag

## Test the rules (not scored)

Wait about a minute after Task 5 (trap 6).

Block 1 - from ngfw-vm1, which has the Tag. Everything should be blocked:

```bash
gcloud compute ssh ngfw-vm1 --zone=`cat ~/zone` --tunnel-through-iap --quiet --command="curl -sS -o /dev/null -m 5 -w 'www.gov.pl: %{http_code}\n' https://www.gov.pl ; curl -sS -o /dev/null -m 5 -w 'www.esteri.it: %{http_code}\n' https://www.esteri.it/it/ ; curl -sS -o /dev/null -m 5 -w 'www.example.com: %{http_code}\n' https://www.example.com ; ping -c 2 -W 2 66.249.66.1 | tail -2"
```

You should see a "timed out" error and the code 000 for each of the three sites, then 100% packet loss for the ping. The first SSH creates a key pair and may print warnings; ignore them.

Block 2 - from ngfw-vm2, which has no Tag. Everything should work:

```bash
gcloud compute ssh ngfw-vm2 --zone=`cat ~/zone2` --tunnel-through-iap --quiet --command="curl -sS -o /dev/null -m 5 -w 'www.gov.pl: %{http_code}\n' https://www.gov.pl ; curl -sS -o /dev/null -m 5 -w 'www.esteri.it: %{http_code}\n' https://www.esteri.it/it/ ; curl -sS -o /dev/null -m 5 -w 'www.example.com: %{http_code}\n' https://www.example.com ; ping -c 2 -W 2 66.249.66.1 | tail -2"
```

You should see a real HTTP code for each site (200, or a 3xx or 403 from sites that redirect or refuse scripts: any code other than 000 means the connection got through), then 0% packet loss.
