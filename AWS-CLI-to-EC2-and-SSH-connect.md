###1. Create key pair pem which is the key to access the ec2 launched by it.
`$ aws ec2 create-key-pair --region us-west-2 --key-name miniHw1 --query 'KeyMaterial' --output text > mini1.pem`

`$ chmod 400 mini1.pem`

###2. Set up the security group of this ec2 which means the network accessing of this EC2. We make SSH inbound allowed here at port 22 and can be connected from everywhere.
`$ aws ec2 create-security-group --group-name mini1Group --description "mini1 security group"`

`$ aws ec2 authorize-security-group-ingress --group-id sg-xxxxxx --protocol tcp --port 22 --cidr 0.0.0.0/0`

###3. Run instance with specifying the AMI and spec.
`$ aws ec2 run-instances --image-id ami-7172b611 --count 1 --instance-type t2.micro --key-name mickaws --security-group-ids sg-fe872287 `



###4. You will get a json response here. Copy the value of "InstanceId" field and query its status.
`$ aws ec2 describe-instances --filters "Name=instance-id,Values=i-xxxxx"`

###5. You will get a json response about this instance by id. Copy the value of "PublicDnsName" field. Change directory to your .pem location and ssh your ec2 with the "PublicDnsName".
`$ ssh -i mini1.pem ec2-user@xxxxxx.us-west-2.compute.amazonaws.com`


###6. You will see welcome message of this instance. Then, you can do anything to this machine. Be nice. :) 

###7. To start/stop an Amazon EC2 instance by id
` aws ec2 describe-instances`

`aws ec2 start-instances --instance-ids <value>`

`aws ec2 stop-instances --instance-ids <value>`