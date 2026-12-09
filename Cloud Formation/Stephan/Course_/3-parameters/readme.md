# **Doubts**

- Data types clear view
- VPC,subnet, CIDR Calculations

# **Public Parameters**

In CloudFormation, **Public Parameters** usually refer to publicly available parameters stored in AWS Systems Manager (SSM) Parameter Store.

AWS publishes commonly required configuration values, so you don't have to manually maintain them.

A very common example is **the latest Amazon Machine Image (AMI) ID**.

## **1. Real-world example: Latest Amazon Linux AMI**

Suppose you want to create an EC2 instance.

Normally, you need to specify an AMI ID:

```
ImageId: ami-0123456789abcdef0
```

But AMI IDs vary by AWS region and change when new AMI versions are released.

Instead, you can use an AWS public SSM parameter:

```
Parameters:
  LatestAmiId:
    Type: AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>
    Default: /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64

Resources:
  MyEC2:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: !Ref LatestAmiId
      InstanceType: t2.micro
```

**What happens here?**

1. AWS maintains the public SSM parameter containing the latest Amazon Linux AMI ID.
2. CloudFormation reads that parameter.
3. `!Ref LatestAmiId` returns the actual AMI ID.
4. EC2 launches using that AMI.

You don't need to manually update the AMI ID in your template.

## **2. Where are these public parameters stored?**

AWS maintains public parameters under paths such as:

```
/aws/service/ami-amazon-linux-latest/
```

Some examples:

| Public parameter                                                                | Purpose                              |
| ------------------------------------------------------------------------------- | ------------------------------------ |
| `/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64`         | Latest Amazon Linux 2023 AMI         |
| `/aws/service/ami-amazon-linux-latest/al2023-ami-minimal-kernel-default-x86_64` | Latest minimal Amazon Linux 2023 AMI |

You can explore available public parameters in the AWS Systems Manager Parameter Store console.

## **3. Private vs Public SSM Parameters**

| Feature       | Public parameters             | Private parameters                  |
| ------------- | ----------------------------- | ----------------------------------- |
| Maintained by | AWS or publishers             | You / your organization             |
| Accessibility | Publicly available values     | Account-specific                    |
| Example       | Latest Amazon Linux AMI ID    | Production DB hostname              |
| Purpose       | Reusable public configuration | Organization-specific configuration |

## **4. Three things to remember in CloudFormation**

| Concept              | Example                              | Meaning                                 |
| -------------------- | ------------------------------------ | --------------------------------------- |
| Normal parameter     | `Type: String`                       | User provides input                     |
| SSM parameter        | `AWS::SSM::Parameter::Value<String>` | Retrieves an existing SSM parameter     |
| Public SSM parameter | `/aws/service/...`                   | Retrieves an AWS-published public value |

**Interview-ready answer:**

"Public parameters in AWS Systems Manager Parameter Store are publicly available configuration values maintained by AWS or other publishers. In CloudFormation, we commonly use them to retrieve the latest AMI ID without hardcoding it. For example, we can use the AWS public parameter path for the latest Amazon Linux AMI with the parameter type AWS::SSM::Parameter::Value. CloudFormation resolves the parameter and uses the returned AMI ID while creating the EC2 instance."

**Important:** Public parameters don't mean that your EC2 instance or AWS resources become public. Only the parameter value is publicly accessible.
