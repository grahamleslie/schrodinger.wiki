The `Dockerfile.schrodinger` is an ordinary `Dockerfile` with `schrodinger` appended so Schrodinger knows where to find it. You can [use a multi-stage pipeline to build, test, and deploy code](https://docs.docker.com/develop/develop-images/multistage-build/#use-multi-stage-builds) through Schrodinger.

This example `Dockerfile.schrodinger` will test and build a static website with node, then upload it to an S3 bucket.  Note that **Secrets** would need to be injected for the AWS CLI image.

```dockerfile
FROM node:10
RUN mkdir /app
WORKDIR /app
COPY . /app
RUN npm install
RUN npm test
RUN npm run build

FROM amazon/aws-cli:latest
WORKDIR /app
COPY --from=0 /app .
CMD aws s3 cp /app/ s3://bucket/ --recursive
```