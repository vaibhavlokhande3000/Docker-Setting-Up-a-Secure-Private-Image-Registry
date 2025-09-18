# Setting Up a Secure Private Image Registry

Security matters—especially when companies rely on confidentiality. Public repos like Docker Hub work for open-source, but proprietary software and internal tools need protection. Exposed images risk breaches, compliance issues, and IP theft.

That’s why enterprises use private Docker registries—to keep images secure, accessible only to the right people. This guide will show you how to set up a private Docker registry using docker.io/registry, ensuring full control over your containerized assets. Let’s go!

## Step 1: Search and Pull the Registry Container:

<img width="1433" height="665" alt="image" src="https://github.com/user-attachments/assets/acf367f0-3a3e-4bc8-a415-69483a59aa41"/>

<pre> docker pull registry </pre>

<img width="983" height="173" alt="image" src="https://github.com/user-attachments/assets/bbe5d5e2-7517-4222-b7bd-2ef133dbe12a" />

## Step 2: Run the Registry Container:

<pre>docker run -d -p 5000:5000 --name my-private-registry registry</pre>

<img width="813" height="86" alt="image" src="https://github.com/user-attachments/assets/f0ebe3fe-994e-4230-b9bc-e31acf8b28ac" />

Boom! Your registry is now running on port 5000. Check if it’s up with:

<pre>docker ps</pre>

<img width="1782" height="332" alt="image" src="https://github.com/user-attachments/assets/40dd43c2-2c40-4cb5-b444-0dfc8517c642" />

## Step 3: Tag and Push an Image:

Now that we have our private registry running, let’s push an image to it.

Now, tag it to point to your private registry:

<pre>docker tag your-registry localhost:5000/your-registry</pre>

<pre>docker push localhost:5000/your-registry</pre>

<img width="1231" height="270" alt="image" src="https://github.com/user-attachments/assets/21536cf9-7821-4e99-9128-3a725d9b0585" />

## Step 4: Check Your Image in the Registry:

<pre>curl -X GET http://localhost:5000/v2/_catalog</pre>

## Step 5: Pull the Image from the Registry:

Now, let’s test pulling the image back from our registry (because trust, but verify):

<pre>docker pull localhost:5000/your-registry</pre>

<img width="969" height="143" alt="image" src="https://github.com/user-attachments/assets/a47ed6f3-4635-4c83-940f-df132f6c0ba4" />

### If this works, congratulations—you now have your own private Docker registry!



