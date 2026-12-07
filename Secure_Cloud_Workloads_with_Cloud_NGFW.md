# Secure Cloud Workloads with Cloud NGFW

Six checkpoints: one each in Tasks 1, 3 and 4, two in Task 2, and one in Task 5 that needs all three tagged rules. Tasks 1, 2 and 4 are done from Cloud Shell. Tasks 3 and 5 are done in the Console (trap 1). The traffic tests at the end are not scored.

Status: Tasks 1, 2 and 4 passed in a real run (60 of 100). Tasks 3 and 5 as written here follow the lab's own Console steps and have not been confirmed yet.

## Known lab traps/bugs (read first)

1. Make the firewall policy (Task 3) and the three tagged rules (Task 5) in the Console, not with gcloud. Seen in a real run: a policy and rules made with gcloud had exactly the lab's settings, yet the checks "Create a global network firewall policy" and "Create an NGFW Essential Rule scoped with Tag" scored 0. The reason is not known.
2. The names can change per lab instance. The lab text here uses the prefix gcc (gcc-vpc-tag, gcc-vpc-client, gcc-fw-policy), but the lab's own Task 1 has a line saying the prefix is one of gcc, ngfw or cymbal. Look at Task 2 on your lab page: the Tag name it shows gives your prefix. Setup assumes gcc; if yours is different, change it right after Setup as described there. A wrong prefix = every check scores 0.
3. The lab's Task 1 export lines are not needed here. Setup saves the values to files instead, so nothing is lost if Cloud Shell reconnects.
4. Binding the Tag right after creating it can fail with a not-found or permission error for a few seconds. Wait 20 seconds and run that block again.
5. On the Firewall policies page, the Create firewall rule button at the top makes an ordinary VPC rule. For Tasks 4 and 5 the rule must go inside the policy: click the policy name first, then Create firewall rule on the policy's own page.
6. In the rule form, Target starts on Apply to all and Action can end up on Allow. For the three rules in Task 5, set Secure tags and Deny, and after creating each one check its row in the table: it must say Secure tags, Egress and Deny.
7. The red "Destination filter is required" message in the rule form only means no destination is chosen yet. It clears when you pick the geolocations, the threat list or the FQDN. Leave IP ranges empty.
8. The lab tests with a 2 second timeout. That is tight: a slow site can time out on ngfw-vm2 even though nothing blocks it. The test blocks here allow 5 seconds.
9. New rules take up to a minute to apply, and the checker lags too. After creating something, wait a minute before clicking its check. If a check fails, wait 30-60 seconds and click again.
10. If a Cloud Shell block fails with a permission error that names your student account, do that one step in the Console with the lab's own steps for it, then continue here with the next block.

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

Now compare the prefix with your lab page (trap 2). If Task 2 there says gcc-vpc-tag, continue. If it says ngfw-vpc-tag or cymbal-vpc-tag, run one line to change it before going on: `echo "ngfw" > ~/prefix` or `echo "cymbal" > ~/prefix`.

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

You should see one line starting with tagValues/ followed by a number. If the first command fails, see trap 4.

Check my progress: Bind the tag to the VM instance

## Task 3. Global network firewall policy (Console)

Use your prefix where these steps say gcc.

1. Navigation menu > VPC Network > Firewall. Click Create Firewall Policy.
2. Policy name: gcc-fw-policy. Description: Cloud NGFW Essentials. Deployment scope: Global. Click Continue.
3. Click Continue two more times (the rules come later).
4. Click Associate, select the ngfw-vpc network, click Associate.
5. Click Create. Wait until gcc-fw-policy shows under Network firewall policies with 1 VPC network in the Associated with column.

Check my progress: Create a global network firewall policy

## Task 4. SSH rule, not scoped with a Tag

```bash
gcloud compute network-firewall-policies rules create 2000 --firewall-policy=`cat ~/prefix`-fw-policy --global-firewall-policy --direction=INGRESS --action=allow --src-ip-ranges=35.235.240.0/20 --layer4-configs=tcp:22 --description="allow ssh traffic from identity-aware-proxy ranges"
gcloud compute network-firewall-policies rules describe 2000 --firewall-policy=`cat ~/prefix`-fw-policy --global-firewall-policy --format="value(priority,direction,action,match.srcIpRanges.list())"
```

You should see 2000, INGRESS, allow and 35.235.240.0/20.

Check my progress: Create an NGFW Essential Rule

## Task 5. Three rules scoped with the Tag (Console)

Use your prefix where these steps say gcc. Open the policy first (trap 5): VPC Network > Firewall > under Network firewall policies click gcc-fw-policy.

For each of the three rules, click Create firewall rule and set:

- Direction of traffic: Egress
- Action on match: Deny
- Logs: Enabled
- Target: Secure tags > Select scope for tags > your project > Key 1: gcc-vpc-tag, Value 1: gcc-vpc-client

Then the part that differs:

1. Priority 4000. Description: block egress traffic to Poland and Italy. Destination filters > Geolocations: select Poland (PL) and Italy (IT). Click Create.
2. Priority 5000. Description: block egress traffic to search engine crawlers. Destination filters > Google Cloud Threat Intelligence: select Search engine crawlers, click OK. Click Create.
3. Priority 6000. Description: block egress traffic to specific FQDN www.example.com. Destination filters > FQDNs: www.example.com. Click Create.

Leave everything else at its default. After each Create, wait for the rule to appear in the table before starting the next one.

To confirm all three from Cloud Shell:

```bash
gcloud compute network-firewall-policies describe `cat ~/prefix`-fw-policy --global --format="table(rules[].priority,rules[].direction,rules[].action,rules[].description)"
```

You should see 2000 INGRESS allow, and 4000, 5000 and 6000 each EGRESS deny with its description. If one of the three says allow, click its priority in the Console, Edit, set Deny, Save (trap 6).

Check my progress: Create an NGFW Essential Rule scoped with Tag

## Test the rules (not scored)

Wait about a minute after Task 5 (trap 9).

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
