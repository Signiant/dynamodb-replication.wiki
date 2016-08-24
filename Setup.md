The replication solution is deployed to AWS using CloudFormation.  A CloudFormation preprocessor is used to minify the lambda function source code and inject it into the json template prior to creating the stack.  

### Building the Template
1. Clone the repository:  
```git clone https://github.com/Signiant/dynamodb-replication.git```  
```cd dynamodb-replication```

2. Install dependencies:  
```npm install```

3. Run the build process:  
```npm run build```  

The build process will output the final CloudFormation template to ```dist/replicator.cfn.json```