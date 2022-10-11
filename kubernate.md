1. API Access
2. Namespaces
3. Kubeconfig
4. API Maturity
5. Deployment Overview
6. Deployment Specs
7. Deployment Config



API Access


• Kubernetes has a powerful REST-based API. The entire 
architecture is API-driven. Knowing where to find resource 
endpoints and understanding how the API changes 
between versions can be important to ongoing 
administrative tasks, as there is much ongoing change and 
growth. Currently, there is no process for deprecation.


 
• As we learned in the Architecture chapter, the main agent 
for communication between cluster agents and from 
outside the cluster is the kube-apiserver. A curl query to 
the agent will expose the current API groups. Groups may 
have multiple versions, which evolve independently of 
other groups, and follow a domain-name format with 
several names reserved, such as single-word domains, the 
empty group, and any name ending in .k8s.io. 



• Such an API group is seen here: 

`
$ curl https://127.0.0.1:6443/apis -k
....


{

"name": "apps",
"versions": [
{
"groupVersion": "apps/v1beta1",
"version": "v1beta1" 
},
{
"groupVersion": "apps/v1beta2",
"version": "v1beta2"
} 
], 
},
`
.... 
