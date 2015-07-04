All Members:

Ideally would have denormalized data, so we don't have to do all these lookups on events / transactions  
In the mean time, we should create template level subscriptions for all members.  
  

onCreated - All Members, we load all the data into a collection  

we then do a template level subscription to that collection  

we do all our filtering and routing on that client side collection  