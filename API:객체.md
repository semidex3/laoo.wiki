# 객체의 유형

Roll20 API 전체에서 사용되는 여러 유형의 객체가 있습니다. 여기에 각각의 간단한 목록과 그 내용, 기본 속성과 함께 포함 된 속성이 나와 있습니다. 일반적인 경험 규칙에서 밑줄 (_)로 시작하는 속성은 **읽기 전용** 이므로 변경할 수 없습니다. 또는을 사용하여 객체의 속성에 액세스 `obj.get("property")`하고 `obj.set("property", newvalue)`또는을 사용하여 새 값을 설정 해야합니다 `obj.set({property: newvalue, property2: newvalue2})`.

**참고** :`id` 개체 의 속성은 전역 적으로 고유 한 ID입니다. 개체 유형이 다르더라도 두 개체가 같아야합니다. 또한 개체의 ID는 자주 액세스되고 변경되지 않으므로 원하는 경우 `obj.id`대신 사용할 수있는 바로 가기를 사용할 수 있습니다 `obj.get("_id")`(둘 중 하나만 사용 가능).

## Path
## Text
## Graphic (Token/Map/Card/Etc.)
## Page
## Campaign
## Player
## Macro
## Rollable Table
## Table Item
## Character
## Attribute
## Ability
## Handout
## Deck
## Card
## Hand
## Jukebox Track
## Custom FX
## imgsrc and avatar property restrictions
## Using the Notes, GMNotes, and Bio fields [Asynchronous]
## Working with Character Sheets

# 객체 생성

# 객체 삭제


# 전역 객체


# 객체 검색 및 필터
API는 객체를 찾는 데 사용할 수 있는 몇 가지 함수를 제공합니다.

## getObj(type, id)
이 함수는 _type객체와를 패스하면 단일 객체를 얻 습니다 _id. 가능할 때마다 다른 find 함수보다이 함수를 사용하는 것이 가장 좋습니다. 단 하나의 객체만으로 전체 객체 컬렉션을 반복 할 필요가 없습니다.

```javascript
on("change:graphic:represents", function(obj) {
    if(obj.get("represents") != "") {
       var character = getObj("character", obj.get("represents"));
    }
});
```

## findObjs(attrs)
이 함수에 속성 ​​목록을 전달하면 배열과 일치하는 모든 객체가 반환됩니다. 이것은 모든 페이지의 모든 유형의 모든 객체에서 작동합니다. 따라서 table top 객체로 작업하는 경우 _type 및 _pageid에 대한 필터를 적어도 포함하고 싶을 것입니다.

```javascript
var currentPageGraphics = findObjs({                              
  _pageid: Campaign().get("playerpageid"),                              
  _type: "graphic",                          
});
_.each(currentPageGraphics, function(obj) {    
  //Do something with obj, which is in the current page and is a graphic.
});
```

다음과 같은 옵션 목록이있는 객체를 포함하는 선택적인 두 번째 인수를 전달할 수도 있습니다.

* caseInsensitive (true / false) : true 인 경우 문자열 속성은 문자열의 대소 문자와 상관없이 비교됩니다.

```javascript
var targetTokens = findObjs({
    name: "target"
}, {caseInsensitive: true});
//Returns all tokens with a name of 'target', 'Target', 'TARGET', etc.
```


## filterObjs(callback)
각 객체에 대해 제공된 콜백 함수를 실행하고 콜백이 true를 반환하면 객체가 결과 배열에 포함됩니다.

```javascript
var results = filterObjs(function(obj) {    
  if(obj.get("left") < 200 && obj.get("top") < 200) return true;    
  else return false;
});
//Results is an array of all objects that are in the top-left corner of the tabletop.
```

## getAllObjs()

Game (모든 유형)에있는 모든 객체의 배열을 반환합니다. filterObjs를 호출하고 `true`모든 객체를 반환하는 것과 같습니다 .

## getAttrByName(character_id, attribute_name, value_type)
특성이없는 경우 문자 시트의 기본값을 사용하여 특성 값을 가져옵니다. 선택적 매개 변수이며 "현재"또는 "최대"를 지정하는 데 사용할 수 있습니다.`value_type`

`getAttrByName`것입니다 만 속성의 값을 가져가 아닌 속성은 객체 자체. "현재"또는 "최대"이외의 속성의 속성을 참조하거나 속성의 속성을 변경하려면 위의 다른 기능 중 하나를 사용해야합니다 `findObjs`.

이름에 대소 문자가 혼용되는 반복 섹션에서 값을 가져 오려고 시도 할 때 사용 불일치가 있음에 유의하십시오. 반복 섹션의 이름은 모두 소문자로 전달되어야합니다. attribute_name의 나머지 부분은 원래의 경우에 있어야합니다. (IE : "repeating_Skills_XyZ_Name"이 작동하지 않습니다. "repeating_skills_XyZ_Name"이 작동하고 "repeating_Skills_XyZ_Name"의 값을 가져옵니다).

getAttrByName다음과 같은 행동을 할 수 있습니다 :

```javascript
// current and max are completely dependent on the attribute and game system
// in question; there is no function available for determining them automatically
function myGetAttrByName(character_id,
                         attribute_name,
                         attribute_default_current,
                         attribute_default_max,
                         value_type) {
    attribute_default_current = attribute_default_current || '';
    attribute_default_max = attribute_default_max || '';
    value_type = value_type || 'current';

    var attribute = findObjs({
        type: 'attribute',
        characterid: character_id,
        name: attribute_name
    }, {caseInsensitive: true})[0];
    if (!attribute) {
        attribute = createObj('attribute', {
            characterid: character_id,
            name: attribute_name,
            current: attribute_default_current,
            max: attribute_default_max
        });
    }

    if (value_type == 'max') {
        return attribute.get('max');
    } else {
        return attribute.get('current');
    }
}
```
