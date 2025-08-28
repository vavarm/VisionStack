# Vision Stack dedicated to annotate datasets and train YOLO models (MLflow + MinIO + Label Studio)

This guide describes a fully open-source, collaborative ML pipeline for YOLO models, using **MLflow**, **MinIO**, **Label Studio**.

## Requirements

- [Docker](https://docs.docker.com/engine/install/)

## 1. Start the Stack

- Create a `.env` file based on `.env.example`

- Start the stack

```bash
docker compose up -d
```

### List of services

- Label Studio → http://localhost:8080

- YOLO ML backend

- MinIO Console → http://localhost:9001

- MinIO S3 API → http://localhost:9000

- MLflow UI → http://localhost:5000

> The MLFlow container is based on a custom image because the official image misses the `boto3` library which is necessary to communicate with the MinIO instance.

> The YOLO ML backend doesn't have an official image, then a custom image is built when starting the stack

## 2. Configure MinIO

- Login into `http://minio:9001` with the admin credentials

- Create buckets:

  - raw-datasets
  - datasets
  - mlflow-artifacts

## 3. Annotate Datasets

- Open Label Studio: http://localhost:8080

- Create a project (Object Detection template)

- Configure MinIO storage as `Source Cloud Storage` in the project settings (`Settings/Cloud Storage`):

  - Storage Type: AWS S3

  - Endpoint: http://minio:9000

  - Bucket Name: raw-datasets

  - Bucket Prefix: <mydataset>

  - Access Key: <user> (e.g., admin)

  - Secret Key: <password> (e.g., password)
 
  - Treat every bucket object as a source file: Enabled
 
  - Use pre-signed URLs: Disabled

- Upload images in MinIO

  - Bucket: raw-datasets

  - Folder: <mydataset>

- Annotate images

- Export dataset

- Create new DVC and Git repos for the dataset based on https://github.maf-roda.com/vracaud-minuzzi/yolo-dvc-mlflow-demo

## Optionnal: Pre annotate datasets

You can pre annotate datasets in `Label Studio` using the `YOLO ML backend` service.

To do it:

- Enable `Legacy Tokens` in `Menu/Organization/API Tokens Settings`
- Copy the legacy token from `Profile Picture/Account & Settings/Legacy Token` into `LABEL_STUDIO_API_KEY` in the `.env` file
- Restart the stack (cf [1.](#1-start-the-stack))
- Place the Yolo model you want to use (official or custom one) in the `yolo-backend/models` directory
- Link the model with your `Label Studio` project in the `Settings/Model` tab:
  - Name: YOLO (Not important)
  - Backend URL: http://yolo-backend:9090
  - Interactive preannotations: True
- Add the model to the project config in `Settings/Labeling Interface/Code`

Example with a custom model:

```XML
<View>
  <Image name="image" value="$image"/>
  <RectangleLabels name="label" toName="image"
        model_path="plum-big-purple-orientor.pt" 
        model_score_threshold="0.5"
        opacity="0">
    
    <Label value="Fruit" background="#1eff00"/>
    <Label value="Stem" background="#ff4d00"/>
  </RectangleLabels>
</View>
```

> - model_path: the model path in the `yolo-backend/models` directory
> - model_score_threshold: detections will be displayed if above this value

For more information: https://labelstud.io/tutorials/yolo
