문제의 오답률 가져오기 API
----
  1번부터 15번까지의 모든 문항에 대한 오답률을 가져온다.

* **URL**

  /api/wrong_rate

* **Method:**

  `POST`
  
*  **요청 파라미터**

   없음

* **요청 본문(HTTP Body에 넣어야 할 데이터)**
  ```javascript
    { "quiz":[
      {
         "questionNumber":1,
         "selectedAnswer":1,
         "tf":true,
         "section":0
      },
      {
         "questionNumber":1,
         "selectedAnswer":1,
         "tf":true,
         "section":0
      },
      {
         "questionNumber":1,
         "selectedAnswer":1,
         "tf":true,
         "section":0
      },
      {
         "questionNumber":1,
         "selectedAnswer":1,
         "tf":true,
         "section":0
      },
      {
         "questionNumber":1,
         "selectedAnswer":1,
         "tf":true,
         "section":0
      },
      {
         "questionNumber":1,
         "selectedAnswer":1,
         "tf":true,
         "section":0
      },
      {
         "questionNumber":1,
         "selectedAnswer":1,
         "tf":true,
         "section":0
      },
      {
         "questionNumber":1,
         "selectedAnswer":1,
         "tf":true,
         "section":0
      }
   ] }
  ```
  

* **Success Response:**

  * **Code:** 200 <br />
    **Content:**
   ``` javascript 
   [
     { questionNumber : 1, wrongRate : 35.6 },
     { questionNumber : 2, wrongRate : 52.6 },
     { questionNumber : 3, wrongRate : 55.6 },
   ]
   ```

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/api/wrong_rate",
      dataType: "json",
      type : "post",
      success : function(r) {
        console.log(r);
      }
    });
  ```