# OCI Three-Tier Architecture

The **Three-Tier Architecture** is a widely adopted enterprise design pattern that separates applications into three logical layers:

* **Web Layer (Presentation Layer)**

* **Application Layer (Business Logic Layer)**

* **Database Layer (Data Layer)**

This model enhances security, scalability, availability, and manageability in cloud environments.

## 🏗 Architecture Flow with WAF

**Internet → DNS → OCI WAF → Public Load Balancer → Backend Set → Application Servers → Database Servers**


                Internet
                    |
                    |
             +------------+
             |    DNS     |
             +------------+
                    |
                    |
             +------------+
             |  OCI WAF   |
             +------------+
                    |
                    |
        +----------------------+
        | Public Load Balancer |
        |   (Public Subnet)    |
        +----------------------+
                    |
                    |
            +---------------+
            |  Backend Set  |
            +---------------+
                    |
                    |
    +----------------------------------+
    |      Application Servers         |
    |    (App Subnet - Private)        |
    +----------------------------------+
                    |
                    |
    +----------------------------------+
    |        Database Servers          |
    |     (DB Subnet - Private)        |
    +----------------------------------+

* DNS resolves the application domain to the Load Balancer’s public IP.

* OCI WAF inspects traffic, blocking malicious requests (SQL Injection, XSS, CSRF, DDoS).

* Public Load Balancer distributes traffic across backend application servers.

* Application Servers (private subnet) process business logic and API requests.

* Database Servers (private subnet) handle persistent data storage and queries.

## 🔧 OCI Components

<img width="900" height="557" alt="image" src="https://github.com/user-attachments/assets/1c36cca8-68a7-4d95-a583-1cceb96281d3" />

## 🔄 Traffic Flow

1. User Access → DNS resolves domain → WAF filters malicious traffic → request reaches Load Balancer.

2. Load Balancer → Listens on port 80/443, terminates SSL, performs health checks, forwards traffic to backend set.

3. Backend Set → Routes requests using policies (Round Robin, Least Connections, IP Hash).

4. Application Servers → Execute business logic, authentication, API processing.

5. Database Servers → Handle queries (MySQL 3306, Oracle 1521, PostgreSQL 5432).

6. Response Returned → Data flows back through Load Balancer → User.


## Create Subnets with Dedicated Route Tables and Security Lists

Create separate subnets for the Application Tier, Load Balancer Tier, and Database Tier, with a dedicated Route Table and Security List associated with each subnet.

```
asus_pvt_subnet
 ├── asus_rt
 └── asus_sl

asus_web_subnet
 ├── asus_web_rt
 └── asus_web_sub_sl

asus_db_subnet
 ├── asus_db_rt
 └── asus_db_sub_sl
```

<img width="1370" height="552" alt="image" src="https://github.com/user-attachments/assets/f7eabe2a-cfd5-4935-acee-7a80d87f8a38" />
