# FE 

## Component tree

![airbnb2](https://user-images.githubusercontent.com/41738385/118481904-fe7eff80-b74e-11eb-9102-d8abe241f950.png)

## Dummy data 

### HeroImage 

```javascript
const DUMMY = {
  heroURL:
    "https://github.com/codesqurd-master-DD/fe-w12-airbnb/blob/main/dist/img/banner.jpg?raw=true",
};
```
### 가까운 여행지 둘러보기

```javascript
const DUMMY = {
  title: "가까운 여행지 둘러보기",
  contents: [
    {
      location: "서울",
      imageURL:
        "https://github.com/codesqurd-master-DD/fe-w12-airbnb/blob/main/dist/img/loaction_1.jpg?raw=true",
      type: "도보",
      time: 30,
    },
    {
      location: "의정부시",
      imageURL:
        "https://github.com/codesqurd-master-DD/fe-w12-airbnb/blob/main/dist/img/loaction_1.jpg?raw=true",
      type: "차",
      time: 50,
    },
    {
      location: "대구",
      imageURL:
        "https://github.com/codesqurd-master-DD/fe-w12-airbnb/blob/main/dist/img/loaction_1.jpg?raw=true",
      type: "차",
      time: 130,
    },
    {
      location: "대전",
      imageURL:
        "https://github.com/codesqurd-master-DD/fe-w12-airbnb/blob/main/dist/img/loaction_1.jpg?raw=true",
      type: "도보",
      time: 150,
    },
    {
      location: "광주",
      imageURL:
        "https://github.com/codesqurd-master-DD/fe-w12-airbnb/blob/main/dist/img/loaction_1.jpg?raw=true",
      type: "차",
      time: 200,
    },
    {
      location: "수원시",
      imageURL:
        "https://github.com/codesqurd-master-DD/fe-w12-airbnb/blob/main/dist/img/loaction_1.jpg?raw=true",
      type: "차",
      time: 120,
    },
    {
      location: "울산",
      imageURL:
        "https://github.com/codesqurd-master-DD/fe-w12-airbnb/blob/main/dist/img/loaction_1.jpg?raw=true",
      type: "차",
      time: 240,
    },
    {
      location: "부천시",
      imageURL:
        "https://github.com/codesqurd-master-DD/fe-w12-airbnb/blob/main/dist/img/loaction_1.jpg?raw=true",
      type: "차",
      time: 60,
    },
  ],
};
```

### 어디서나, 여행은 살아보는 거야!

```javascript
const DUMMY = {
  title: "어디서나, 여행은 살아보는 거야",
  contents: [
    {
      imageURL:
        "https://github.com/codesqurd-master-DD/fe-w12-airbnb/blob/main/dist/img/theme_1.jpg?raw=true",
      themeTitle: "자연생활을 만끽할 수 있는 장소",
    },
    {
      imageURL:
        "https://github.com/codesqurd-master-DD/fe-w12-airbnb/blob/main/dist/img/theme_2.jpg?raw=true",
      themeTitle: "독특한 공간",
    },
    {
      imageURL:
        "https://github.com/codesqurd-master-DD/fe-w12-airbnb/blob/main/dist/img/theme_3.jpg?raw=true",
      themeTitle: "집 전체",
    },
    {
      imageURL:
        "https://github.com/codesqurd-master-DD/fe-w12-airbnb/blob/main/dist/img/theme_all.jpg?raw=true",
      themeTitle: "반려동물 동반 가능",
    },
  ],
};

```

 

## Skill to use

- 정적 UI는 Chakra 라이브러리를 사용한다. 
- 상태 관리는 Recoil을 사용하되, 먼저 useReducer, contextAPI로 완성 후 리팩토링 한다.
- Calendar, Modal, Chart는 오픈소스 컴포넌트 형태로 만들어서 사용 및 배포한다.

