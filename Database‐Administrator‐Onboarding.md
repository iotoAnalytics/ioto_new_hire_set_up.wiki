# Neo4j

Graph databases consist of **nodes** and **relationships**. Nodes represent data, and relationships connect nodes, while also having the potential to contain data of their own. This page goes over the different types of nodes and relationships that exist in our Neo4j database.

## Nodes

Nodes are primarily filtered by label. Labels can be thought of as classes, and nodes can contain multiple labels. At the time of writing, these are the labels currently used in our database:

![image.png](/.attachments/image-7a73cdc7-41f6-4d09-8ced-107245e206bd.png)

## Relationships

Relationships are primarily filtered by type. Types can be thought of as classes, and relationships can contain only one type. At the time of writing, these are the types currently used in our database:

![image.png](/.attachments/image-4b10361d-84e9-493c-987c-382f3f9e3221.png)

These relationship types are *currently* (subject to change as database evolves) used as follows:

- **`IS_INCUMBENT_OF`:** Person &rarr; Government
- **`OWNS`:** Person &rarr; SocialNetworkAccount
- **`BELONGS_TO_SOCIAL_NETWORK`:** SocialNetworkAccount &rarr; SocialNetwork
- **`POSTED`:** SocialNetworkAccount &rarr; SocialNetworkPost
- **`IS_DIVISION_OF`:** Municipality &rarr; Province | Province &rarr; Country
- **`GOVERNS`:** Government &rarr; Municipality

## Graph Notebook

We use **graph-notebook**, an extension of JupyterLab, to interact with our database outside of production. To use Graph Notebook:

1. Add `127.0.0.1    localhost    openparl.cluster-ro-cia2zobysfwo.us-west-2.neptune.amazonaws.com` to a new line in your **hosts** file. To find your **hosts** file:
   - Windows: Go to `C:\Windows\System32\drivers\etc\hosts`
   - MacOS/Linux: Go to `/etc/hosts`
2. Go to the **goverlytics** repository.
3. `cd openparl`
4. Ask your team lead for the Neptune proxy key pair. You will need this to access the database. Save this file under `goverlytics/openparl`.
5. Go [here](https://us-west-2.console.aws.amazon.com/ec2/home?region=us-west-2#ModifyInboundSecurityGroupRules:securityGroupId=sg-0b2882d6fc8e333e5) and add your IP to the Neptune proxy list.
6. `make pbu`
7. When the docker build is complete, you will see a few links. Use them to access the `graph-notebook` environment.

## Tips

- Please don't query the entire database at once. You will have a hard time viewing this data. Only do this if you want to dump the database into some external analysis tool.. but even this will become a computationally expensive use case on your end as the database grows. Learn to filter data with openCypher.