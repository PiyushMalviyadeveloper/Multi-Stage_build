# Docker Multi-Stage Build Demo

This project demonstrates the difference between **single-stage** and **multi-stage Docker builds** using a simple Node.js application.

The goal is to understand how Docker images can be optimized by reducing unnecessary components and keeping only what is required to run the application.

---

## Project Structure

```
Multi-Stage_build/
├── node_single_build/
├── node_multi_build/
└── README.md
```

* `node_single_build/` → Traditional Docker build (larger image)
* `node_multi_build/` → Optimized multi-stage build (smaller image)

---

## ⚙️ About the Project

Both folders contain the same Node.js application.

The only difference is **how the Docker image is built**.

* In the single-stage build, everything is included in one image.
* In the multi-stage build, the build process and runtime environment are separated.

---

## Single-Stage Build

In this approach, all dependencies, build tools, and unnecessary files remain inside the final image.

### Drawbacks:

* Large image size (~1.1GB)
* Includes unnecessary system tools and cache
* Not ideal for production

---

## 🚀 Multi-Stage Build

In this approach, the application is built in one stage and only the required files are copied into a smaller, final image.

### ✅ Benefits:

* Much smaller image (~129MB)
* No unnecessary build tools
* Cleaner and more secure

---

## 🔍 Key Observation

While exploring both containers, it was found that:

* Application code size is almost the same
* `node_modules` size is also similar
* The major difference comes from system-level files

The `/usr` directory in the single-stage image was **~1.1GB**,
while in the multi-stage image it was only **~122MB**

This shows that **base image and system dependencies play a major role in image size**

---

## How to Run

### Single-stage build

```
cd node_single_build
docker build -t single-app .
docker run -p 3000:3000 single-app
```

---

### Multi-stage build

```
cd ../node_multi_build
docker build -t multi-app .
docker run -p 3000:3000 multi-app
```

---

##  What I Learned

* Docker images include more than just application code
* Multi-stage builds help separate build and runtime environments
* Choosing a lightweight base image (like Alpine) makes a huge difference
* Most of the image size comes from system libraries, not the app itself

---

## Conclusion

Multi-stage builds are an essential practice in Docker for creating efficient and production-ready images.

By using them along with lightweight base images, we can significantly reduce image size and improve performance.

---

## Final Note

This project was created to understand Docker concepts practically by comparing real outputs inside containers instead of just relying on theory.
