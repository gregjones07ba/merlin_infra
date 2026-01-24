# merlin_infra
Deployment for Merlin gen-AI DM

# Deploy

1. https://github.com/gregjones07ba/merlin_api/actions
1. Click the build
1. Copy the pipeline id from the URL: https://github.com/gregjones07ba/merlin_api/actions/runs/[pipeline id]
1. Edit the value of API_VERSION in cdk/cdk/merlin_stack.py
1. cd cdk
1. cdk deploy

# Take Down

1. cd cdk
1. cdk destroy
