# 스마트팜 
 - 농 · 림 · 축 · 수산물의 생산, 가공, 유통 단계에서 정보 통신 기술(ICT)을 접목하여 지능화된 농업 시스템
![image](https://user-images.githubusercontent.com/50102538/153986451-1dc00f8c-c71d-40ff-acb3-16d1c6ff83dd.png)

## 스마트팜 전체 아키텍쳐

![image](https://user-images.githubusercontent.com/73984822/153985145-9d0209c4-5063-4928-b011-0f6ae24c620d.png)

## 스마트팜 구조
- Arduino mega board 2560 사용
- 서보모터와 LED, 디스플레이, 습도 센서
![image](https://user-images.githubusercontent.com/50102538/153986077-b5b5223f-2cc1-48c4-b417-c63e67bc3c60.png)


## Main UI

![image](https://user-images.githubusercontent.com/73984822/153985780-91557062-05a5-4555-a059-ed5abaf62063.png)

#### arduino에서 sensor 데이터 가져오기 
```javascript

//getSensor.js
// 아두이노와 server 연결
const port = new SerialPort("COM5", {
  baudRate: 9600,
});

const parser = port.pipe(new Readline({ delimiter: "\n" }));

//아두이노에서 데이터 추출
parser.on("data", async (data) => {
      console.log("got word from arduino: ", data);
      data
        .split(",")
        .map((word) => parseInt(word))
        .map((word) => array.push(word));
      await Sensor.create({ //아두이노에서 가져온 데이터 db에 저장
        temp: array[0],
        humidity: array[1],
        cdc: array[2],
        water: array[3],
      });


//src/controllers/sensorController.js

// db에 저장한 센서값을 front에 전달 -> 전달된 센서값을 front에서 
 const sensors = await Sensor.findOne().sort({ _id: -1 }).limit(1); 

  const dataObject = {
    temp: sensors.temp,
    humidity: sensors.humidity,
    cdc: sensors.cdc,
    water: sensors.water,
  };

  return res.send(dataObject);
```

### LED 제어 버튼

![image](https://user-images.githubusercontent.com/73984822/153985977-a0ecc3dd-f49f-49aa-b201-2c836d2f2ae3.png)


#### LED 제어 : server에서 arudino로 데이터 전송하기
```javascript

//src/controllers/lightController.js

//dataType 함수를 통해 데이터 전송
export const off = (req, res) => {
  let data = "led";
  let light = "a";
  dataType(data, light); 
  res.send("ok");
};

//getSensor.js

//dataType을 통해 받은 light을 port.write()을 통해 arudino로 전달

export const dataType = (datatype, light) => {
//...윗부분 생략
  } else if (datatype === "led") {
switch (light) {
      case "a":
        console.log("a");
        port.write("a");
        break;
}
//... 아랫부분 생략
```

## Chartpage UI

![image](https://user-images.githubusercontent.com/73984822/153985858-982bfb8f-1604-4292-a5b6-f81b4dda9518.png)


#### chart에 사용되는 데이터 전송 api

```javascript
export const getChartData = async (req, res) => {
  let sendArray = [];

  const { startDate, endDate } = req.body;  //차트의 시작날짜 , 끝날짜 front로부터 전달받기

  if (req.body) {
    const datas = await Sensor.find({
      createdAt: { $gt: startDate, $lt: endDate },  //시작날짜와 끝날짜 사이의 데이터 받기
    });

    datas.forEach((element) => {  //front에서 원하는 데이터 형식으로 가공
      let dataArray = [];
      let day = element.createdAt
        .toLocaleString()
        .slice(6, 10)
        .replaceAll(" ", "");
      let time = element.createdAt.toLocaleString().slice(15);
      let day_time = day + " " + time;

      dataArray.push(day_time);
      dataArray.push(element.temp);
      dataArray.push(element.humidity);
      dataArray.push(element.cdc);
      dataArray.push(element.water);
      sendArray.push(dataArray);
    });

    const dataObject = { sendArray };

    return res.send(dataObject);  //front에게 데이터 전달
  } else {
    return res.send("No body!");
  }
};
```

