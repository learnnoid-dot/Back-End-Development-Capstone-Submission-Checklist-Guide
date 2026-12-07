# Back-End Development Capstone — Submission Checklist & Guide

**Passing Grade:** 70% (42 / 60 points)

**Total Tasks:** 30 (2 points each)

## Module 1: Getting Started (`Back-End-Development-Pictures`)

* \[ \] **Task 1 (URL):** Public GitHub URL of `README.md` in `Back-End-Development-Pictures`

  * *Format:* `https://github.com/<username>/Back-End-Development-Pictures/blob/main/README.md`

* \[ \] **Task 2 (Text Output):** PyTest output showing `test_health` and `test_count` marked as `PASSED`

  * *File Name:* `exercise1-count-health-passing`

* \[ \] **Task 3 (Text Output):** PyTest output confirming all 5 Get Pictures tests passed

  * *File Name:* `exercise2-get-pictures-passing`

* \[ \] **Task 4 (Text Output):** PyTest output showing POST picture tests passed successfully

  * *File Name:* `exercise4-post-picture-passing`

* \[ \] **Task 5 (Text Output):** PyTest output confirming update and delete picture tests passed

  * *File Name:* `exercise6-delete-picture-passing`

## Module 2: Creating Get Songs Service with Flask (`Back-End-Development-Songs`)

* \[ \] **Task 6 (URL):** Public GitHub repository URL with the exact name `Back-End-Development-Songs`

  * *Format:* `https://github.com/<username>/Back-End-Development-Songs`

* \[ \] **Task 7 (Text Output):** `curl` command and output showing `/health` endpoint response with status `OK`

  * *File Name:* `songs-ex1-health-curl`

* \[ \] **Task 8 (Text Output):** `curl` command and output showing `GET /song` endpoint response with song data

  * *File Name:* `songs-ex2-get-song-curl`

* \[ \] **Task 9 (Text Output):** `curl` command and output confirming successful `PUT` request with updated song data

  * *File Name:* `songs-ex5-put-song-passing`

* \[ \] **Task 10 (Text Output):** `curl` command and output confirming successful `DELETE` operation

  * *File Name:* `songs-ex6-delete-song-passing`

## Module 3: Main Django Application (`Back-end-Development-Capstone`)

* \[ \] **Task 11 (URL):** Public GitHub repository URL with the exact name `Back-end-Development-Capstone`

  * *Format:* `https://github.com/<username>/Back-end-Development-Capstone`

* \[ \] **Task 12 (Text Output):** Terminal output showing complete and successful Django migrations

  * *File Name:* `django-migrate`

* \[ \] **Task 13 (Screenshot):** Django application running locally with URL, navigation, and band content

  * *File Name:* `django-app-browser.jpg`

* \[ \] **Task 14 (Screenshot):** Modal dialog opened from the `/songs` page (Lyrics modal)

  * *File Name:* `django-song-modal.jpg`

* \[ \] **Task 15 (Screenshot):** Photos page showing a single photo and page context

  * *File Name:* `django-photos.jpg`

## Module 4: Deploy Your Application and Services

### IBM Code Engine (Pictures Service)

* \[ \] **Task 16 (Text Output):** Terminal output showing active Code Engine project details

  * *File Name:* `deploy-getpic-1`

* \[ \] **Task 17 (Text Output):** Terminal output confirming application creation using `ibmcloud ce app create`

  * *File Name:* `deploy-getpic-2`

### OpenShift (Songs Service & MongoDB)

* \[ \] **Task 18 (Screenshot):** OpenShift Deploy Image page with ImageStream `mongo` and Tag `latest`

  * *File Name:* `deploy-getsong-1.png`

* \[ \] **Task 19 (Screenshot):** Mongo running as an application in OpenShift Topology

  * *File Name:* `deploy-getsong-2.png`

* \[ \] **Task 20 (Text Output):** Terminal output confirming successful execution of `oc new-app` for Songs service

  * *File Name:* `deploy-getsong-3`

* \[ \] **Task 21 (Text Output):** Terminal output confirming route creation for Songs service using `oc expose`

  * *File Name:* `deploy-getsong-4`

* \[ \] **Task 22 (Screenshot):** Successful `/health` endpoint response for the deployed Songs service

  * *File Name:* `deploy-getsong-5.jpg`

### Kubernetes & Django Full-Stack Deployment

* \[ \] **Task 23 (Text Output):** Terminal output showing successful Django migrations for `Songs` and `Photos` apps

  * *File Name:* `django-songs-photos-migrate`

* \[ \] **Task 24 (Text Output):** Terminal output confirming successful Docker image build

  * *File Name:* `deploy-getdjango-1`

* \[ \] **Task 25 (Text Output):** Terminal output confirming successful Kubernetes deployment using `kubectl apply`

  * *File Name:* `deploy-getdjango-3`

* \[ \] **Task 26 (Screenshot):** Deployed Django application running in a browser

  * *File Name:* `deploy-getdjango-4.jpg`

* \[ \] **Task 27 (Screenshot):** Songs page rendered with a visible list of songs

  * *File Name:* `deploy-getdjango-5.jpg`

* \[ \] **Task 28 (Screenshot):** Pictures page rendered in the deployed Django application

  * *File Name:* `deploy-getdjango-6.jpg`

* \[ \] **Task 29 (Screenshot):** Django Admin login page accessible

  * *File Name:* `deploy-getdjango-7.jpg`

* \[ \] **Task 30 (Screenshot):** Concerts page rendered with concert data

  * *File Name:* `deploy-getdjango-8.jpg`

## Pre-Submission Verification Rules

1. Ensure all three GitHub repositories are **Public** and match the exact case-sensitive names.

2. Ensure every file name matches the required name and extension (`.jpg` vs `.png` vs plain text).

3. Ensure terminal outputs include both the **executed command** and the **full success response**.