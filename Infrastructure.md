## Tech stack

### UI

- [React 18](https://react.dev/blog/2022/03/29/react-v18) is the main web app framework
- [Redux Toolkit](https://redux-toolkit.js.org/) is used for managing global app state and managing API queries
- [Apache Echarts](https://echarts.apache.org/en/index.html) is used for bar, scatter, and histogram plots
- [CytoscapeJS](https://js.cytoscape.org/) is used for network plots
- [MapLibre](https://maplibre.org/) is used for displaying the map component
- [Material UI](https://mui.com/material-ui/) is used for other UI components


### API

- [NodeJS](https://nodejs.org/en) is used as the base server
- [AWS Lambda](https://aws.amazon.com/lambda/) and [API Gateway](https://aws.amazon.com/api-gateway/) is used for serving the API. 
- [AWS Serverless Express](https://www.npmjs.com/package/aws-serverless-express) is used to support running the API locally as well as compiling and starting the API on AWS Lambda

## Deployments

[GitHub Actions](https://github.com/features/actions) are used to deploy the UI and API whenever any changes are made to the `main` branch in the open-virome repo.

The [frontend workflow](https://github.com/serratus-bio/open-virome/blob/main/.github/workflows/deploy-frontend.yaml) installs all packages, builds js and html files, and uploads to an S3 CDN bucket. This workflow is only run when changes are made to the `/frontend` directory.

The [API workflow](https://github.com/serratus-bio/open-virome/blob/main/.github/workflows/deploy-api.yaml) installs all packages, creates .env file with secrets, builds nodejs server, and deploys to an AWS lambda function. This workflow is only run when changes are made to the `/api` directory.

## API data sources

### Knowledge graph

[Neo4j community edition](https://aws.amazon.com/marketplace/seller-profile?id=23ec694a-d2af-4641-b4d3-b7201ab2f5f9) is deployed with an [AWS Cloudformation](https://aws.amazon.com/cloudformation/) stack. The knowledge graph is generally used for cluster related functionality, i.e.  aggregating a local neighbourhood. More details can be found in the [virus-knowledge-graph](https://github.com/serratus-bio/virus-knowledge-graph) repo. Knowledge graph backups are stored in the [serratus-graph bucket](https://us-east-1.console.aws.amazon.com/s3/buckets/serratus-graph?region=us-east-1&bucketType=general&tab=objects)

### PostgreSQL database

The app uses the [Logan PSQL](https://github.com/serratus-bio/logan-backend) database as the primary datasource for fetching identifiers and results. More details on our query builder can be found in [this wiki](https://github.com/serratus-bio/open-virome/wiki/Query-Builder). The Logan database is an updated version of the [Serratus database](https://github.com/ababaian/serratus/wiki/SQL-Schema). PSQL backups are stored in the [serratus-aurora-20210406 bucket](https://us-east-1.console.aws.amazon.com/s3/buckets/serratus-aurora-20210406?region=us-east-1&bucketType=general&tab=objects)

### CDN: S3 Bucket

Bundled Webapp resources are served from the [open-virome-webapp bucket](https://us-east-1.console.aws.amazon.com/s3/buckets/open-virome-webapp?region=us-east-1&bucketType=general&tab=objects)


Pre-computed MWAS results are retrieved from the [serratus-mwas bucket](https://us-east-1.console.aws.amazon.com/s3/buckets/serratus-mwas?region=us-east-1&bucketType=general&tab=objects)
