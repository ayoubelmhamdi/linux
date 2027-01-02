### [Oracle vm](./oracle-vm.md)
allow MOSH on `ORACLE VM`
search for ingress in security_lists in vnc or subnet: start from this link: https://cloud.oracle.com/networking/vcns/

latest (2027-01-01):
- Virtual Cloud Networks (select vnc from the list)
- securyty TAB
- Security Lists (security list from the list)
- Security Rules TAB
- Ingress Rules.

| Stateless | Source | Source Port Range |
|---|---|---|
| FALSE | CIDR `0.0.0.0/0` | *(leave empty)* |


| Protocol | Port | Description |
|---|---|---|
| TCP | `22` | SSH |
| TCP | `60000-61000` | MOSH |
| TCP | `4000` | LiteLLM |

### [AWS VM](./aws-vm.md)

allow MOSH on `AWS VM`
```bash
ip="203.0.113.25"
instance_id="i-0b7c12ada840f70ab"
gh_group=$(aws ec2 describe-instances --instance-ids $instance_id --region $AWS_REGION --query 'Reservations[0].Instances[0].SecurityGroups[0].GroupId' --output text)

aws ec2 authorize-security-group-ingress --group-id $gh_group --ip-permissions "IpProtocol=udp,FromPort=60000,ToPort=61000,IpRanges=[{CidrIp=$ip/32,Description=Mosh}]" --region $AWS_REGION


aws ec2 revoke-security-group-ingress --group-id $gh_group --security-group-rule-ids $instance_id --region $AWS_REGION

aws ec2 authorize-security-group-ingress --group-id $gh_group --ip-permissions "IpProtocol=udp,FromPort=60000,ToPort=61000,IpRanges=[{CidrIp=$ip/32,Description=Mosh}]" --region $AWS_REGION
```
