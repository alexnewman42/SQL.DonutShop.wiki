This is the project for the advanced SQL class at WGU. Creation of a database for handling donut orders, insertion of data into the database, and then a query including a couple of inner joins.

CREATE TABLE Donut (
  Donut_ID          SMALLINT     UNSIGNED NOT NULL UNIQUE,
  Donut_Name        VarChar(20)  NOT NULL,
  Donut_Description VarChar(255) NOT NULL,
  Donut_UnitPrice   FLOAT        NOT NULL,
  PRIMARY KEY (Donut_ID));

CREATE TABLE Customer (
  Customer_ID        INT         UNSIGNED NOT NULL UNIQUE,
  Customer_LName     VARCHAR(30) NOT NULL,
  Customer_FName     VARCHAR(30) NOT NULL,
  Customer_Address   VARCHAR(30) NOT NULL,
  Customer_AptNum    VARCHAR(4)  NOT NULL,
  Customer_City      VARCHAR(20) NOT NULL,
  Customer_State     CHAR(2)     NOT NULL,
  Customer_Zip       CHAR(5)     NOT NULL,
  Customer_Hphone    CHAR(12)    NOT NULL,
  Customer_Ophone    CHAR(12)    NOT NULL,
  Customer_Cphone    CHAR(12)    NOT NULL,
  PRIMARY KEY (Customer_ID));

CREATE TABLE SalesOrder (
  SalesOrder_ID       INT    UNSIGNED NOT NULL UNIQUE,
  Customer_ID         INT    UNSIGNED NOT NULL UNIQUE,
  SalesOrder_Date     DATE    NOT NULL,
  SalesOrder_Notes    TEXT,  
  PRIMARY KEY (SalesOrder_ID),
  FOREIGN KEY (Customer_ID) REFERENCES Customer(Customer_ID));
  
CREATE TABLE SalesLine (
  Donut_ID          SMALLINT     UNSIGNED NOT NULL UNIQUE,
  SalesOrder_ID     INT          UNSIGNED NOT NULL UNIQUE,
  SalesLine_Qty     SMALLINT     UNSIGNED NOT NULL,
  PRIMARY KEY (Donut_ID, SalesOrder_ID),
  FOREIGN KEY (Donut_ID) REFERENCES Donut(Donut_ID),
  FOREIGN KEY (SalesOrder_ID) REFERENCES SalesOrder(SalesOrder_ID) 
  );

CREATE VIEW CustomerInfo AS 
   SELECT Customer_ID, CONCAT(Customer_FName, " ", Customer_LName) AS Customer_FullName, 
          Customer_Address, Customer_AptNum, Customer_City, Customer_State, Customer_Zip,
          Customer_Hphone, Customer_Ophone, Customer_Cphone
   FROM Customer;
   
CREATE INDEX idx_name
   ON Donut (Donut_Name); 

INSERT INTO Donut VALUES (1, "Chocolate", "Chocolate frosting", 1.50);

INSERT INTO Customer 
VALUES (1, "Newman", "Alex", "38 Main St.", "B3", "Asheville", "NC",
                      "28804", "828-555-5555", "828-555-5555", "828-555-5555");

INSERT INTO SalesOrder VALUES (101, 1, "2017-08-13", "Please include napkins");

INSERT INTO SalesLine VALUES (1, 101, 12);


SELECT 	Donut.Donut_ID, Donut.Donut_Name, Donut.Donut_Description, Donut.Donut_UnitPrice, 
             	SalesLine.SalesOrder_ID, SalesLine.SalesLine_Qty,
 	SalesOrder.Customer_ID, SalesOrder.SalesOrder_Date, SalesOrder.SalesOrder_Notes,
Customer.Customer_LName, Customer.Customer_FName, Customer.Customer_Address,                                            Customer.Customer_Address, Customer.Customer_AptNum, Customer.Customer_City, Customer.Customer_State, Customer.Customer_Zip, Customer.Customer_Hphone, Customer.Customer_Ophone, Customer.Customer_Cphone
       
FROM 	Donut, SalesLine, SalesOrder, Customer

WHERE Donut.Donut_ID = SalesLine.Donut_ID
AND 	SalesLine.SalesOrder_ID = SalesOrder.SalesOrder_ID
AND 	SalesOrder.Customer_ID = Customer.Customer_ID;

