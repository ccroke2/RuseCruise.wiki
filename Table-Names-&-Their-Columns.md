CREATE TABLE stockNames
(	stockabrev	VARCHAR(5) NOT NULL,
  	stockname	VARCHAR(50) NOT NULL,
    
	PRIMARY KEY (stockabrev) );


CREATE TABLE portfolio
(	portfolioid	CHAR(4) NOT NULL,
	stockabrev	VARCHAR(5) NOT NULL,
	stockvol	NUMERIC(20,2) NOT NULL,
	stockhigh	NUMERIC(20,2) NOT NULL,
        stocklow	NUMERIC(20,2) NOT NULL,
        stockopen 	NUMERIC(20,2) NOT NULL,
        stockclose 	NUMERIC(20,2),
	stockupdate	TIMESTAMP NOT NULL,
    
    PRIMARY KEY (portfolioid),
    FOREIGN KEY (stockabrev) REFERENCES stockNames(stockabrev) );