# API

* **Default URL**
  http://www.rememberdayz.com

## 이벤트 전체 데이터 가져오기

* **Service**
  events
* **Method**
  `GET`
* **URL**
  ```
  /api/events/?
  (year=<년 필터 : integer (default 현재 연도)>&)
  (month=<월 필터 : integer>&)
  (date=<날짜 필터 : MM/DD>&)
  (type=<이벤트 타입 : string>&)
  ```
* **Request**
* **Response**
  ```
	{
	  [
	    {
	      "id": <event id : integer>,
	      "origin_date": <date : string '%m-%d'>,
              "converted_date": <date : string '%m-%d'>,
	      "is_lunar" : <음력 여부 : boolean>,
	      "title": <title : string>,
	      "summary": <summary : string>,
	      "image_url": <image url : string>,
	      "type": <type : string>
	    },...
	  ]
	}  
  ```

## 이벤트 등록하기

* **Service** 
  events
* **Method**   `POST`
* **URL**   `/api/events/`
* **Request**   
  ```
    {
      "is_lunar" : <음력 여부 : boolean>,
      "origin_date": <date : string '%m-%d'>,
      "converted_date": <date : string '%m-%d'>,
      "title": <title : string>,
      "type": <type : string>
      "image_url": <image url : string>,
      "content" : <content : string>
    }
  ``` 
* **Response**
  `success 200`
  


## 이벤트 특정 데이터 가져오기

* **Service**    events
* **Method**   `GET`
* **URL**   `/api/events/<event id : integer>`
* **Request**
* **Response**   
  ```
    {
      "id": <event id : integer>,
      "origin_date": <date : string '%m-%'>,
      "converted_date": <date : string '%m-%d'>,
      "is_lunar" : <음력 여부 : boolean>,
      "title": <title : string>,
      "type": <type : string>
      "image_url": <image url : string>,
      "summary": <summary : string>,
      "content" : <content : string>
    }
  ```


## 남은 최신 이벤트

* **Service**    events
* **Method**   `GET`
* **URL**   `/api/events/near/`
* **Request** 
* **Response**   
  ```     
   {
      "is_lunar" : <음력 여부 : boolean>,
      "origin_date": <date : string '%m-%d'>,
      "converted_date": <date : string '%m-%d'>,
      "title": <title : string>,
      "type": <type : string>
      "image_url": <image url : string>,
      "content" : <content : string>
    }   
  ```

