Frameworks
Framework

Classification

Considerations

References

React
Languages: JavaScript, TypeScript
 React framework standards

Drupal
Languages: PHP

Cost prohibitive for most use cases.

Ideal for use cases where content is updated frequently, or the business needs to manage content themselves.

Grafana
Languages: JavaScript, TypeScript

Limited to k6 performance testing use cases.


Next.js
Languages: JavaScript, TypeScript

Hypothesis: fast framework with a small footprint which provide full stack web development through a single framework by leveraging server-side and client-side React components.

Next.js will move to Special Use or Adopt when:
- TBD

 React Web UI (NextJS)

 NextJS with NextAuth

Streamlit
Language: Python

Hypothesis: the framework is commonly used across the industry within the data engineer practice. It's natively supported by our adopted data platform, Snowflake, so there are efficiencies to be gained in its use for development of UIs specific to data use cases.

Streamlit will move to Incubate or Retire when:
- A proof of technology is performed to evaluate the efficacy of Streamlit and understand its enablement status.
- Efficiency value is realized for development of data specific use cases as opposed to using the currently adopted React solution.

Vue.js
Language: JavaScript, TypeScript

Hypothesis: fast and lightweight framework

Vue.js will move to Incubate when:
- Proof of Technology concludes measurable benefit can be realized over React based solutions.

Thymeleaf
Languages: Java

Limited to server-side development which limits capabilities.

Not widely used within the enterprise.





Sass

Adds functionality on top of basic CSS for more advanced use cases.

CSS

LMDS and Sass should generally be used instead in all but the most simplistic of use cases.











Which Relational Engine?

When choosing a relational database, a common question is whether to use the MySQL
 or PostgreSQL engine. Engineers should prefer the PostgreSQL engine. PostgreSQL supports advanced features such as database triggers,
database
 templating, and robust index support for better query performance
 while maintaining a similar cost footprint to MySQL.




Engine









Classification









Considerations









Engine









Classification









Considerations








PostgreSQL






Adopt






 




MySQL






Special Use








Preferred for Drupal Content Management System applications.




Engineers researching new AWS products as AWS generally releases MySQL products first.





Oracle






Retire








Cost prohibitive licensing.




Contact your aligned Architect if Oracle is a software or vendor system requirement.




Which NoSQL Type?



Type









Classification









Considerations








Document






Special Use








Data structures that change frequently.




Applications with high throughput needs.




Semi-structured data.





Key-value






Incubate








Simple tasks such as caching frequently used data and storing data that lacks complex relationships.




Applications with high throughput needs.





Wide-column






Retire






 




Graph






Retire






 



API Protocols

Several standards exist for exchanging data between applications. Selecting a protocol
 based upon workload characteristics is a key decision that will drive framework solution options.


In general the REST protocol has a lower barrier to entry and is well suited for
 simple/smaller products. Alternatively, GraphQL affords flexibility and optimizes performance in that in can combine data from multiple resources in a single request while allowing the client to specify exactly what data they need.




Protocol









Classification









Considerations








REST






Adopt








Better support for complex queries and performance optimization.





GraphQL






Adopt








Flexible and efficient read operations.




Create and update operations are complex.





Pub/Sub






Special Use








Real-time nature benefits time sensitive use cases.




Reduces tight coupling between services.





Webhook






Research








Hypothesis: lightweight solution to trigger (or receive) an action in another system. May be of particular use as an integration pattern for third-party services.








Webhook will move to Adopt when:

- Hypothesis is confirmed with demonstrable benefit over already adopted REST protocol.



