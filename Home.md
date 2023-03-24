# Rule Engine Architecture Design

## General:
We would like to build a new service which is used to upsell membership or digital product to users. This system need to have serveral advantages:
1. Elastic strategy according to different product commercialization stages and different countries. 
2. Extract the core business logic from the infrastructure code and ORM code.
3. Strategy need to easy to read and easy to change.
## Design:
Based on the "General" idea, we would like to use rule-engine to achieve this. while we investigated some open-source rule-engine projects, we found that all of them provide the basic rule execution function. That's why we need to develop a new rule-engine based on that according to our business. We have several candidates for open-source rule-engine, famous Drools and simple EasyRule:
#### Drools:
* Pros: Rich feature, provide state and non-state feature and visual tools to create and monitor rules.
* Cons: Too complex, long learning curve.
#### EasyRule:
* Pros: Simple, easy to learn, non-state feature which is enough for us, also non-state can improve high throughout.
* Cons: Less feature, no visual tools to create rules
## Architecture:
* Use regional configuration for rule lists and templates to support different business strategies.
* When business strategies change, they only affect configuration
* When a new value needs to be retrieved from database, add the rest of the api to related service.
![](https://raw.githubusercontent.com/sunriseyoung/diagram/main/rule-engine-architecture.drawio.png)
### Steps:
1. App call rule engine system with header payload.
2. Get rule list name and region context from parameter, determine which pojo. predicates, rule list and templates need to be used.
3. Batch call remote service according to the code inside predicate and use the result to assemble the boolean value for the predicate interface funtion.
4. Set these boolean values from predicate to the pojo which will be used in rule-engine later.
5. Pass the rule list and Pojo to rule-engine(EasyRule) to get the target template.
6. Assemble the template and return as rule engine system response to the request.
