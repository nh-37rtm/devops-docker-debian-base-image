


# README

## commands history


# install for dev environement

pip install .[dev] --no-cache-dir

( BUILDX_EXPERIEMENTAL=1 cd $VIRTUAL_ENV/devops-shared-data/ ; 
    docker buildx build . -f ./docker-files/debian-base/Dockerfile -t devops-base )


