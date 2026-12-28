
- [Oracle vm](./oracle-vm.md)

```bash
ip="203.0.113.25"
instance_id="i-0b7c12ada840f70ab"
gh_group=$(aws ec2 describe-instances --instance-ids $instance_id --region $AWS_REGION --query 'Reservations[0].Instances[0].SecurityGroups[0].GroupId' --output text)

aws ec2 authorize-security-group-ingress --group-id $gh_group --ip-permissions "IpProtocol=udp,FromPort=60000,ToPort=61000,IpRanges=[{CidrIp=$ip/32,Description=Mosh}]" --region $AWS_REGION


aws ec2 revoke-security-group-ingress --group-id $gh_group --security-group-rule-ids $instance_id --region $AWS_REGION

aws ec2 authorize-security-group-ingress --group-id $gh_group --ip-permissions "IpProtocol=udp,FromPort=60000,ToPort=61000,IpRanges=[{CidrIp=$ip/32,Description=Mosh}]" --region $AWS_REGION


```
