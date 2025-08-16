# Serverlesspresso coffee shop

Serverlesspresso is a pop-up coffee shop serving premium espresso drinks at conferences and events. With a team of world-class baristas, they can brew up to 1,000 drinks per day for customers.

In this workshop, the task is to build a serverless application that:
- Accepts customer orders
- Notifies customers when their drinks are ready
- Scales reliably to meet demand
- Manages the workflow of individual drinks
- Authenticates customers securely

The coffee bar opens in two hours—let’s get started.

---

## How the Coffee Bar Works

The ordering process follows these steps:

1. **QR Code Ordering**
   - Overhead monitors display a QR code that refreshes every five minutes.
   - Each QR code is valid for a maximum of 10 drinks within its time window.
   - Once the limit is reached, the QR code disappears, preventing overload.

   ![Display App](architecture/displayApp.png)

2. **Customer Places an Order**
   - Customers scan the QR code and use the Ordering App (a mobile web app).
   - The backend validates the order, generates an order number, and makes it available to the baristas.

3. **Barista Workflow**
   - Baristas see new orders in the Barista App.
   - They can update the status to indicate whether a drink is in progress, completed, or canceled.

4. **Order Updates**
   - Customers receive real-time status updates on their device.
   - Overhead monitors also display the queue of upcoming and completed drinks.

---

## Application Structure

The application consists of several microservices integrated with frontends and powered by AWS services.

**Backend AWS Services**
- **AWS Step Functions** – orchestrates the order workflow
- **Amazon EventBridge** – routes and choreographs events
- **AWS Lambda** – runs serverless business logic
- **Amazon API Gateway** – provides API endpoints
- **Amazon DynamoDB** – stores orders and status data
- **Amazon Cognito** – manages authentication
- **AWS AppSync Events** – powers real-time WebSocket updates

**Frontends (already deployed)**
- **Display App** – shown on overhead monitors; displays QR codes and live order queues
- **Barista App** – tablet-based interface for baristas to manage orders
- **Ordering App** – mobile app for customers to place orders

---

## Backend Flow

The system flow works as follows:

1. Frontend applications communicate with the backend via **Amazon API Gateway**.
2. **AWS Lambda** functions validate and process requests.
3. **Amazon DynamoDB** stores persistent order data.
4. **Amazon EventBridge** routes events to trigger workflows.
5. **AWS Step Functions** manage the orchestration of the order lifecycle.
6. Updates are published back to frontends in real time via **AWS AppSync Events**.

Each event is emitted to a custom EventBridge bus named:

```

Serverlesspresso

```

![Main Architecture](architecture/se-0-architecture.svg)

---

## EventBridge Workflows

EventBridge coordinates several workflows in the system:

1. **New Order Workflow**  
   ![New Order Workflow](architecture/se-mod2-NewOrder4.svg)

2. **Order Manager Workflow**  
   ![Order Manager Workflow](architecture/se-mod2-OrderManagerwf3.svg)

3. **Workflow Started Event**  
   ![Workflow Started Event](architecture/se-mod2-WorkflowStarted3.svg)

---

## Step Functions Workflow

The Step Functions workflow manages the orchestration of drink orders, moving them through the states of ordered, in progress, completed, or canceled.

![Step Functions Workflow](architecture/stepfunctions_graph.png)

The workflow definition is available at:  
```

templates/OrderProcessorWorkflow\.asl.json

```

---

## Deployment with CloudFormation

The infrastructure is deployed using the CloudFormation template:

```

templates/workshop-self-service.yaml

```

This provisions all required AWS resources, including:

- **Frontend Applications**: Display App, Barista App, and Ordering App  
- **Backend Services**: DynamoDB, API Gateway, and Lambda functions  
- **Real-Time Updates**: AppSync for WebSockets  
- **Authentication**: Cognito for secure user authentication  

---

## Frontend Applications

### 1. Display App
- **Purpose**: Shows QR codes and the live order queue on overhead monitors.  
- **Features**:
  - QR code display  
  - Real-time updates of order status  
- **Technology**: Vue.js, AWS AppSync Events  
- **Key Components**:
  - `QR.vue` – handles QR code display  
  - `UpcomingOrders.vue` – shows pending orders  
  - `OrderPickup.vue` – shows completed orders  

### 2. Barista App
- **Purpose**: Enables baristas to manage drink orders.  
- **Features**:
  - Update orders as in progress, completed, or canceled  
  - Receive real-time updates on incoming orders  
- **Technology**: Vue.js, AWS AppSync Events  
- **Key Components**:
  - `OrderSelector.vue` – order selection and status updates  
  - `IoT.vue` – IoT integrations for order handling  

### 3. Ordering App
- **Purpose**: Allows customers to place and track their drink orders.  
- **Features**:
  - Menu browsing and order placement  
  - QR code scanning for authentication  
  - Real-time order status updates  
- **Technology**: Vue.js, AWS Cognito, AWS AppSync Events  
- **Key Components**:
  - `Menu.vue` – shows the drink menu  
  - `QRScanner.vue` – handles QR code scanning  
  - `Status.vue` – displays live order status  

**Shared Features Across Frontends**
- Real-time updates via AppSync Events  
- Authentication via Amazon Cognito  
- Deployment using AWS Amplify  

---

## Real-Time Messaging with WebSockets

The frontends use a publish-subscribe pattern:  
- Customers subscribe via the AWS SDK  
- The backend publishes order updates  
- The SDK manages WebSocket connections and reconnections automatically  

**Advantages**:
- Supports fan-out to thousands of connected devices  
- Preferred over Amazon SNS for modern web application updates  

---

## Configuration

The hosted frontends require configuration to connect to your backend. Each app requires the same settings but must be configured individually.

To configure:
- Use AWS CloudShell to run CLI commands  
- Connect the frontends securely to your backend  

---

## Next Steps

- Create an EventBridge rule to route Validator events to the `OrderProcessor` workflow  
- Test the setup by mocking Validator events  
- Connect the frontends to your backend and run an end-to-end test  

With the system in place, Serverlesspresso will be ready to serve customers at scale.
