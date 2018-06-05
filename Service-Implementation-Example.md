# AWS using API Gateway, CloudFront, S3 

An example implementation comprises an API Gateway instance proxying requests to S3 (storage). S3 can be optionally fronted by CloudFront for caching, compression, lower latency. The implementation would ideally be created by a CloudFormation script (or Serverless script) for ease of deployment. 

Update is achieved by adding all new NWs to one S3 bucket (with filename equal to the id) and then updating the file returned by the /nw/messages method with the ids of the new messages (and other metadata as determined by the file format). 

## Features 

* Highly available (see AWS availability stats) 
* Low cost (TODO estimate) 
* Denial-of-service attack resistant (see AWS documentation) 
* Enormously scalable without intervention 
* No infrastructure updates required by owner 
* Throttling control in API Gateway available 
* API Gateway gathers usage statistics viewable in graphs 
* AWS manages all components 
* Data can be updated manually if desired (by uploading relevant files to S3 bucket manually). Not a great idea but possible 
* AWS SDK (library for talking to AWS REST APIs via HTTPS) available for 9 programming languages and popular mobile platforms. Straightforward to submit files to S3. 