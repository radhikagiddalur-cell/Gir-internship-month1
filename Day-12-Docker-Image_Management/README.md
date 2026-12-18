# Day 12 — Docker Image Management & Push

**Name:** Giddalur Radhika  
**Student ID:** STU-00059  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Date:** 13 December 2026  
**Focus:** Docker Image Management  

## Topics covered

Docker Hub · Image tags · `docker login` · `docker tag` · `docker push` · `docker pull` · `docker images` · `docker image rm`

---

## 1. Connect to the Linux EC2 instance
<img width="1470" height="956" alt="Screenshot 2026-12-14 at 9 17 52 PM" src="https://github.com/user-attachments/assets/99246855-fc66-49c2-a393-61032096d19c" />
<img width="1470" height="956" alt="Screenshot 2026-12-14 at 9 17 38 PM" src="https://github.com/user-attachments/assets/89f22211-c5bb-4ac7-b7d8-b2648658870f" />

Use an Ubuntu EC2 instance and an SSH key named `Aws.pem`.

On your **Mac terminal**, move to the folder containing your key:

```bash
cd ~/Downloads
```

Restrict access to the private key:

```bash
chmod 400 "Aws.pem"
```

Connect using the public DNS name shown on **your own** EC2 console:

```bash
ssh -i "Aws.pem" ubuntu@YOUR_EC2_PUBLIC_DNS
```

Replace `YOUR_EC2_PUBLIC_DNS` with the Public DNS value for your running instance. Do not copy another person's IP address or hostname.

On the first connection, SSH may ask whether you trust the host. Verify that the hostname is the EC2 instance you intended to access, then type `yes`.

**Security:** Never upload `Aws.pem` or any private key to GitHub or Docker Hub. Do not publish your EC2 public address if it is not intended to be public.

Screenshot: [SSH connection](images/02-aws-ssh-connection.png)

## 2. Check the local Docker images
<img width="1470" height="956" alt="Screenshot 2026-12-14 at 9 13 38 PM" src="https://github.com/user-attachments/assets/2d314192-fb3c-4311-a05c-2f10791dbf7c" />

After connecting to Ubuntu, list local images:

```bash
docker images
```

This displays the repository, tag, image ID, creation time, and size. In the trainer's example, the local image list includes images such as `workshop-app:v1` and `workshop-app:v2`.

You can also use the modern equivalent:

```bash
docker image ls
```

Screenshot: [Local images](images/08-ssh-and-local-images.png)

## 3. Understand image names and tags

A Docker image reference commonly follows this structure:

```text
REGISTRY_USERNAME/REPOSITORY_NAME:TAG
```

Example used in the practical:

```text
radhika0815/workshop-app:v2
```

- `radhika0815` — Docker Hub username / namespace.
- `workshop-app` — repository name.
- `v2` — tag identifying this version.

A tag is a label for a particular image version. It helps distinguish releases such as `v1`, `v2`, and `latest`.

## 4. Create or open a Docker Hub repository
<img width="1470" height="956" alt="Screenshot 2026-12-14 at 9 17 13 PM" src="https://github.com/user-attachments/assets/cfe8e478-67ab-4996-b18b-3b5686ede92a" />

1. Open [Docker Hub](https://hub.docker.com/).
2. Sign in to your account.
3. Open **My Hub → Repositories**.
4. Create a repository named `workshop-app` if it does not already exist.
5. Select the visibility you need. A public repository can be pulled by anyone; use private visibility for work that should not be public.

The screenshots show the repository `radhika0815/workshop-app` and its tags.

Screenshots:
- [Docker Hub account and repositories](images/03-docker-hub-account.png)
- [Repository and tags](images/04-docker-hub-repository.png)

## 5. Sign in to Docker Hub from the EC2 terminal
<img width="1470" height="956" alt="Screenshot 2026-12-14 at 9 17 05 PM" src="https://github.com/user-attachments/assets/6d0ad3f1-03e8-41ee-b92b-550c82917938" />


Run:

```bash
docker login -u YOUR_DOCKERHUB_USERNAME
```

Replace the placeholder with your Docker Hub username. At the password prompt, enter a Docker Hub Personal Access Token (PAT), not your normal account password when token authentication is configured.

Create a token in Docker Hub under **Account Settings → Personal access tokens**. Give it only the permissions required for this task. Treat it like a password.

A successful login displays:

```text
Login Succeeded
```

**Never paste your PAT into this README, a shell command, source code, a screenshot, or a Git repository.** If a token is exposed, revoke it and create a new one.

Screenshot: [Docker login](images/07-docker-login-tag-push.png)

## 6. Tag the local image


The trainer's example tags the local `workshop-app:v2` image with its Docker Hub repository name:

```bash
docker tag workshop-app:v2 YOUR_DOCKERHUB_USERNAME/workshop-app:v2
```

For the account shown in the practical, the command was:

```bash
docker tag workshop-app:v2 radhika0815/workshop-app:v2
```

Check the result:

```bash
docker images
```

You should now see the fully qualified image reference:

```text
YOUR_DOCKERHUB_USERNAME/workshop-app   v2
```

Tagging does **not** upload the image. It adds another name/reference to the same local image ID.

Screenshot: [Tagging and image list](images/07-docker-login-tag-push.png)

## 7. Push the image to Docker Hub
<img width="1470" height="956" alt="Screenshot 2026-12-14 at 9 14 05 PM" src="https://github.com/user-attachments/assets/9339ee48-c5f2-4399-a73c-868ba1b69e31" />


Run:

```bash
docker push YOUR_DOCKERHUB_USERNAME/workshop-app:v2
```

Example from the practical:

```bash
docker push radhika0815/workshop-app:v2
```

Docker uploads the image layers. Some layers may say `Mounted from ...` because Docker Hub already has those layers; this is normal. A successful push ends with a digest line.

Screenshot: [Successful push output](images/07-docker-login-tag-push.png)

## 8. Verify the image on Docker Hub
<img width="1470" height="956" alt="Screenshot 2026-12-14 at 9 15 02 PM" src="https://github.com/user-attachments/assets/cf60b246-7b50-4d98-848a-4f3d1bcde1c2" />

1. Open Docker Hub → **My Hub → Repositories**.
2. Select `workshop-app`.
3. Open the **Tags** tab.
4. Confirm that tag `v2` is listed.

The repository page in the trainer's screenshot shows the `v2` tag and its image digest.

Screenshot: [Verify repository tag](images/04-docker-hub-repository.png)

## 9. Pull the image
<img width="1470" height="956" alt="Screenshot 2026-12-14 at 9 15 24 PM" src="https://github.com/user-attachments/assets/7444dee3-7e78-4b33-b896-32e13589f747" />

To download the image from Docker Hub to another machine (or after removing the local copy), run:

```bash
docker pull YOUR_DOCKERHUB_USERNAME/workshop-app:v2
```

Example:

```bash
docker pull radhika0815/workshop-app:v2
```

Then verify that it exists locally:

```bash
docker images
```

A pull downloads image layers; it does not automatically start a container.

## 10. Correct way to remove local containers and images
<img width="1470" height="956" alt="Screenshot 2026-12-14 at 9 14 17 PM" src="https://github.com/user-attachments/assets/095d657b-2aeb-4a65-9fa9-2113d014a07a" />

The trainer's screenshot shows an unsuccessful attempt:

```bash
docker rmi $(docker images)
```

This fails because `docker images` prints a formatted table, not just image IDs. Docker tries to interpret column headings and size values as image references. It can also fail when a container still uses an image.

Use the following safe sequence instead.

### A. List containers

```bash
docker ps -a
```

This shows running and stopped containers. Identify the container by its **container name or container ID**.

### B. Stop a running container (if needed)
<img width="1470" height="956" alt="Screenshot 2026-12-14 at 9 14 32 PM" src="https://github.com/user-attachments/assets/3d155c30-577a-4c41-b819-2f001d55f728" />

```bash
docker stop CONTAINER_NAME_OR_ID
```

The command expects a container name or ID, not an image tag. For example, `workshop-app:v2` is an image reference, not necessarily a container name.

### C. Remove the container

```bash
docker rm CONTAINER_NAME_OR_ID
```

Only remove containers that you no longer need.

### D. Remove a local image

```bash
docker image rm YOUR_DOCKERHUB_USERNAME/workshop-app:v2
```

Or remove by image ID:

```bash
docker image rm IMAGE_ID
```

If another tag points to the same image ID, Docker may keep the underlying image until all references are removed. If a container still uses it, remove that container first.

**Important:** Removing a local image does not delete the image already pushed to Docker Hub. It only removes the local copy/reference.

Screenshots:
- [Cleanup command errors](images/06-docker-image-cleanup-errors.png)
- [Image list after attempted cleanup](images/05-docker-image-push-output.png)

## 11. Quick command revision

| Purpose | Command |
|---|---|
| List images | `docker images` |
| Sign in | `docker login -u USERNAME` |
| Add a registry tag | `docker tag SOURCE_IMAGE USERNAME/REPOSITORY:TAG` |
| Upload image | `docker push USERNAME/REPOSITORY:TAG` |
| Download image | `docker pull USERNAME/REPOSITORY:TAG` |
| List all containers | `docker ps -a` |
| Stop a container | `docker stop CONTAINER` |
| Remove a container | `docker rm CONTAINER` |
| Remove an image | `docker image rm IMAGE` |

## 12. Practical workflow summary

```bash
# 1. Check local images
docker images

# 2. Sign in (enter PAT when prompted)
docker login -u YOUR_DOCKERHUB_USERNAME

# 3. Tag the local image
docker tag workshop-app:v2 YOUR_DOCKERHUB_USERNAME/workshop-app:v2

# 4. Confirm the tag
docker images

# 5. Push to Docker Hub
docker push YOUR_DOCKERHUB_USERNAME/workshop-app:v2

# 6. Pull to verify/download
docker pull YOUR_DOCKERHUB_USERNAME/workshop-app:v2

# 7. List containers before cleanup
docker ps -a
```

## 13. Important notes from the practical

- The SSH command is run on your Mac; Docker commands are run after you connect to the Ubuntu EC2 terminal.
- Use your own EC2 Public DNS and Docker Hub username.
- Use a Docker Hub PAT at the password prompt. Never commit it.
- `docker tag` labels an existing image; `docker push` uploads it.
- `docker pull` downloads an image but does not run it.
- `docker stop` and `docker rm` operate on containers. `docker image rm` operates on images.
- Do not run broad deletion commands unless you understand exactly what they will remove.

## Repository contents

```text
day12_docker_image_management/
├── README.md
└── images/
    ├── 01-aws-ec2-instance.png
    ├── 02-aws-ssh-connection.png
    ├── 03-docker-hub-account.png
    ├── 04-docker-hub-repository.png
    ├── 05-docker-image-push-output.png
    ├── 06-docker-image-cleanup-errors.png
    ├── 07-docker-login-tag-push.png
    └── 08-ssh-and-local-images.png
```

## ## Learning outcomes

By the end of this Session,I learnt -

- View and manage Docker images stored locally.
- Understand image names, repository names, and tags.
- Sign in to Docker Hub securely.
- Tag a local image for a Docker Hub repository.
- Push an image to Docker Hub and verify the uploaded tag.
- Pull an image from Docker Hub.
- Remove local containers and images safely.
