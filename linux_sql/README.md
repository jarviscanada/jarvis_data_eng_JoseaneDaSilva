# Linux Cluster Monitoring Agent

## Introduction
The purpose of this project is to build a Linux monitoring agent that records hardware information and resource usage via command-line Bash scripts. An instance of psql is created using Docker, and the host data is saved in the database. Scripts to start, stop and create a new psql container, and to create host information and usage tables were created to facilitate psql and table setup. The commands are saved in bash scripts to add new host specifications, and to automatically save host usage information in the database. The project can be used by system analysts to retrieve and analyze hardware information, and generate reports about memory usage and CPU information.
  ### Tech Stack
  - Linux
  - PostgreSQL
  - Docker
  - Bash
  - Crontab
  - Git and GitHub

## Quick Start
  In a Linux OS environment, clone the repository on your own machine. You must have Docker and the psql client installed to instantiate a psql image.

  Run the commands to start the application, following the sequence:
  1. Create and start a psql instance with Docker using `psql_docker.sh`
  ```
  bash ./scripts/psql_docker.sh create postgres <password>
  ```
  2. Manually create a `host_agent` database, and using `ddl.sql`, create the `host_info` and `host_usage` tables
  ```
  psql -h localhost -U postgres -d host_agent -f sql/ddl.sql
  ```
  3. Insert the host hardware specifications data into the database using the `host_info.sh` script
  ```
  bash ./scripts/host_info.sh localhost 5432 host_agent postgres <password>
  ```
  4. Insert the host hardware usage data into the database using the `host_usage.sh` script
  ```
  bash ./scripts/host_usage.sh localhost 5432 host_agent postgres <password>
  ```
  5. Set up a crontab to automate the `host_usage.sh` script to collect information every minute, and save it in the database.
      - Create a crontab job
      ```
      crontab -e
      ```
      - Add the command to run the `host_usage.sh` file every minute
      ```
      * * * * * bash <script path> localhost 5432 host_agent postgres <password> > /tmp/host_usage.log
      ```

## Implementation

  ### Architecture
  A high-level application architecture can be found in the following image:
  ![The application high level architecture diagram. It shows three Linux hosts with scripts inside, and their relation to the database](./assets/architecture_diagram.png)

  ### Scripts
  The project was implemented as a set of scripts, and each script has the following functionality:
  - **psql_docker.sh:** This script starts Docker, creates and starts a psql container with a given username and password. It validates the arguments to check for an existing container, and required information. It can also start or stop a container.

  - **ddl.sql:** This script creates the `host_info` and `host_usage` tables if they do not exist, on the `host_agent` database. It is used to facilitate the table creation process and reduce the manual process of defining the DDL.

  - **host_info.sh:** This script retrieves the host hardware information about host name, CPU, memory and time. It saves the data in the `host_info` table, considering the arguments entered. The host information is saved only once.

  - **host_usage.sh:** This script retrieves the host usage information about free memory, CPU, disk and time. It saves the data in the `host_usage` table, considering the arguments entered.

  - **crontab:** A crontab should be defined to run the `host_usage.sh` script automatically every minute and save the information in the database table.

  ### Database Modeling
  - Table `host_info`

  | Field | Type | Required | Constraints|
  | ----- | ---- | -------- | ---------- |
  | id | serial | yes | primary key |
  | hostname |  varchar | yes | unique |
  | cpu_number | int2 | yes |  |
  | cpu_architecture | varchar | yes |  |
  | cpu_model | varchar | yes |  |
  | cpu_mhz | float8 | yes |  |
  | l2_cache | int4 | yes |  |
  | timestamp | timestamp | yes |  |
  | total_mem | int4 | yes |  |

  - Table `host_usage`

  | Field | Type | Required | Constraints |
  | ----- | ---- | -------- | ----------- |
  | timestamp | timestamp | yes |  |
  | host_id | serial | yes | foreign key to host_info id |
  | memory_free | int4 | yes |  |
  | cpu_idle | int2 | yes |  |
  | cpu_kernel | int2 | yes |  |
  | disk_io | int4 | yes |  |
  | disk_available | int4 | yes |  |

## Test
Manual tests were performed to evaluate the implementations by running the scripts and checking for standard output, errors, or exit code.
To check the host usage crontab automation, the data collection was verified by running queries to retrieve data information from the `host_usage` table. By checking the data collection, the date and time can be verified as confirmation that the automation is running as expected.

## Deployment
  - Copy the script to your machine. You can also clone the repository itself.
  ```
  git clone https://github.com/jarviscanada/jarvis_data_eng_JoseaneDaSilva.git
  ```
  - Follow step 5 in the quick-start section to create a crontab job and automate the script, if you haven’t already.

## Improvements
  - Implement the queries to retrieve data and automate the data report to be sent by email, facilitating the analysis process.
  - Use an external centralized database to enable reuse across multiple hosts.
  - Create a script to automate email alerts on host usage. For example, if memory usage approaches the total available memory.
