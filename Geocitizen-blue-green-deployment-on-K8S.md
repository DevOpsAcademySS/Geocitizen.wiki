1. Install necessary tools:
    - google cloud sdk
     - kubectl
    - docker

2. login to your gcp account
    
    `gcloud init`

    - pick “awxdevops” project
    - choose europe-west1-b zone (it’s under number 17)
    - check list of clusters
    
        `gcloud container clusters list`
    - get cluster credentials for kubectl
    
        `gcloud container clusters get-credentials geocitizen`

3. clone repo from GitHub()

    https://github.com/DevOpsAcademySS/DevOpsAcademySS.git

    - switch to IA-283-mykola-kubernetes branch

        `git checkout IA-283-mykola-kubernetes`

3. Export vars.

    ```
    export CURRENT_VER=$(kubectl get service geocitizen-svc -o=jsonpath='{.spec.selector.version}' --namespace=geocitizen)

    export NEW_VER=$(git log -1 --pretty=%h)
    ```

4. Build new image 
    
    `docker login nexus.geocitizen.link:8093`
    
    `make dockerize`

5. Push new image to registry

    `make push`

6. Deploy green
    
    `make deploy-green`

    **Check if it works.**

7. Switch to green.

    `make switch`

8. Delete blue.

    `make delete-blue`

### Or you can just do:
    
    `make all`