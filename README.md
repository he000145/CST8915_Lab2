# CST8915 Lab 2: Algonquin Pet Store 

**Student Name**: Yiming He
**Student ID**: 041-282-545
**Course**: CST8915 Full-stack Cloud-native Development
**Semester**: Winter 2026

---

## Demo Video

🎥 [Watch Demo Video](https://drive.google.com/file/d/1f1elLtDcK2lyeuXllLNypOYyTjtbhrRd/view?usp=sharing)

---

## Reflection Questions

### What changes did you make to the order-service and product-service to comply with the Configurations and Backing Services factors of the 12-Factor App methodology?

- Configurations： I used environment variables instead of hard-coded settings. In the order-service, I updated the code to load RABBITMQ_CONNECTION_STRING and PORT from the environment. For the product-service, I updated main.rs to load PORT from the environment.
- Backing Services: I deployed RabbitMQ in a single VM and made order-service use the AMQP environment variable to connect with RabbitMQ, so we do not need change any code after we move RabbitMQ, just set the AMQP environment variable.

### Why is it important to use environment variables instead of hard-coding configurations in your application?

    Separate configuration and code for better portability and security. Usually, there will be two environments: first testing in the development environment and then push under production environment. Using hard-coding configuration will leak key information to the public and waste time doing duplicate work (eg, change ip)

### Why is it important to have separate repositories for each microservice? How does this help maintain independence and scalability of each service?

    Separate repositories make each microservice independent. It's kind of a clear division of labor. It will reduces coupling, any change or test won't impact others.

## Links to the three service repositories you created

- order-service: https://github.com/he000145/order-service
- product-service: https://github.com/he000145/product-service
- store-front: https://github.com/he000145/store-front

## Note

- Based on the problems of regions and vCPUs limit, I made 3 VMs instead of 4 VMs and put product-service and order-service into one VM.
![Email proved](/vmLimiteP.png "Email proved")
