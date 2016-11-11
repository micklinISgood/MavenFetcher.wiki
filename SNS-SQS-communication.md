
###Set up a Simple queue service(SQS) in AWS & Change the permission as follows:
![sqs console](https://github.com/micklinISgood/MavenFetcher/blob/master/img/sqs%20setting.png)

###Let this SQS Subscribe SNS
![sns console](https://github.com/micklinISgood/MavenFetcher/blob/master/img/sns%20subscription.png)

###Lookup SNS Amazon Resource Name (ARN) and embed it into your SNS client code
```java
public void publish(String message){
		 PublishRequest publishRequest = new PublishRequest("arn:aws:sns:us-west-2:631081141903:tweet", message);
		 amazonSNSClient.publish(publishRequest);
	}
```
[Full code](https://github.com/micklinISgood/MavenFetcher/blob/master/src/main/java/com/fetcher/snsPublisher.java)
 
###Use snsclient.publish(msg) when fetched data
```java
snsP.publish(done.toString());
```
[Full code](https://github.com/micklinISgood/MavenFetcher/blob/master/src/main/java/com/fetcher/TweetFetch.java#L199)

[official reference](http://docs.aws.amazon.com/sns/latest/dg/SendMessageToSQS.html)