This guide will walk you through the step-by-step installation process for Lescatit, a project developed in **Go**, **Mongo**, **Docker**, and **Kubernetes** technologies, providing URL crawling and categorization functionality.

### Table of Contents

- [Prerequisites](#prerequisites)
- [Installation Steps](#installation-steps)

### Prerequisites

Before you begin the installation, make sure you have the following prerequisite:

- **Operating System**: CentOS (version 8 stream or higher)

### Installation Steps

Follow these steps to install Lescatit:

1. **Download the Latest Version:** Open a terminal and run the following commands:

   ```bash
   LATEST_VERSION=$(wget -qO - https://api.github.com/repos/mtnmunuklu/lescatit/releases/latest \
   | grep tag_name \
   | cut -d '"' -f 4)

   curl -LJO https://github.com/mtnmunuklu/lescatit/archive/refs/tags/$LATEST_VERSION.tar.gz

2. **Extract the Downloaded File:** Run the following command to extract the downloaded file:
   
   ```bash
   FILE_NAME=lescatit-$(echo $LATEST_VERSION | cut -d 'v' -f 2)
   tar -xvf $FILE_NAME.tar.gz
3. **Execute the Setup Scripts:** Navigate to the extracted directory and run the following commands:

   ```bash
   cd $FILE_NAME/scripts
   bash setup_tools.sh
   bash setup_k8s.sh
   bash setup_k8s_first_control_plane.sh
   ```

   Note: The setup scripts will install the necessary dependencies, including Docker and Kubernetes.

You can now proceed to use Lescatit and make API requests to interact with its functionality.