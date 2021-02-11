The 2 things in my opinion doesn't match, I think that normally you use only @Data on POJOs and @Components normally on a class that you will need DI like services(@Service), controllers(@Controller) which have some business logic in action.
Probably the approach that you should've had was @Data on your Business Model Class and another Class with @Component that makes the use of this Business Model Class, just like our Classes that we implement using the  CrudRepository interface. (edited) 


SLACK! https://app.slack.com/client/T85Q0SJ8P/G85J959B8