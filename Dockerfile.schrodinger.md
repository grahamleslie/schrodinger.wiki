The `Dockerfile.schrodinger` is an ordinary `Dockerfile` with `.schrodinger` appended so Schrodinger knows where to find it. It should define all of the steps for your CI process.  You can [use a multi-stage pipeline to build, test, and deploy code](https://docs.docker.com/develop/develop-images/multistage-build/#use-multi-stage-builds) through Schrodinger.

## Schrodinger Options

The `Dockerfile.schrodinger` can begin with a series of Schrodinger-specific options.  Each option should be in the format of `key=value`, with a comment at the beginning of the line, like:

```dockerfile
# name=schrodinger-test

FROM node:10
...
```

* `name`: the name of the container, if it is run.
  * Type: `string`
  * Default: a unique string preceeded by `schrodinger_`, including the **Pipeline** name and a timestamp.
* `run`: should this image be run at the end of the **Pipeline**?
  * Type: `boolean`
  * Default: `true`
* `run_args`: arguments to be passed when running the container, if it is run.
  * Type: `string`
  * Default: `none`
* `remove_existing`: should an existing container with the same `name` be stopped and remove first?
  * Type: `boolean`
  * Default: `false`

## Examples

### Simple Example: Upload a static website to an AWS S3 Bucket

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

### Simple Example: Run a static website on the same Docker Host

This example will run a static website on the same Docker host as Schrodinger.  It passes some arguments to Docker to run the container as a daemon (`-d`), on port `8080` (`-p 8080:8080`), and instructs Schrodinger to first check for an existing container with the same name and if it finds it, remove it.

```dockerfile
# name=schrodinger-test
# run=true
# run_args=-d -p 8080:8080
# remove_existing=true

FROM node:10
RUN mkdir /app
WORKDIR /app
COPY . /app
RUN npm install
RUN npm run build

FROM node:10
WORKDIR /app
COPY --from=0 /app .
CMD npx http-server .
```