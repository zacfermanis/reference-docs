#Frameworks#
React - Adopt
Languages: JavaScript, TypeScript
 React framework standards

Drupal - Special Use
Languages: PHP
Cost prohibitive for most use cases.
Ideal for use cases where content is updated frequently, or the business needs to manage content themselves.

Grafana - Special Use
Languages: JavaScript, TypeScript
Limited to k6 performance testing use cases.

Next.js - Incubate
Languages: JavaScript, TypeScript
Hypothesis: fast framework with a small footprint which provide full stack web development through a single framework by leveraging server-side and client-side React components.

Streamlit - Research
Language: Python
Hypothesis: the framework is commonly used across the industry within the data engineer practice. It's natively supported by our adopted data platform, Snowflake, so there are efficiencies to be gained in its use for development of UIs specific to data use cases.

Streamlit will move to Incubate or Retire when:
- A proof of technology is performed to evaluate the efficacy of Streamlit and understand its enablement status.
- Efficiency value is realized for development of data specific use cases as opposed to using the currently adopted React solution.

Vue.js - Research
Language: JavaScript, TypeScript
Hypothesis: fast and lightweight framework
Vue.js will move to Incubate when:
- Proof of Technology concludes measurable benefit can be realized over React based solutions.

Thymeleaf - Retire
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


API Protocols

Several standards exist for exchanging data between applications. Selecting a protocol
 based upon workload characteristics is a key decision that will drive framework solution options.


In general the REST protocol has a lower barrier to entry and is well suited for
 simple/smaller products. Alternatively, GraphQL affords flexibility and optimizes performance in that in can combine data from multiple resources in a single request while allowing the client to specify exactly what data they need.

GraphQL - Adopt
Webhook - Research
Webhook will move to Adopt when:
- Hypothesis is confirmed with demonstrable benefit over already adopted REST protocol.



