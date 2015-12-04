##/projects 
#####GET

Resoponse Data : JSON (프로젝트의 목록만 보냄)

##/scene 

#####POST 
데이터 형식         : "sceneData" : String(JSONObject)

#####GET 
sceneId=? 원하는 id 보내세여 

Response Data : Json 

example)
```
{  
   "sceneId":1,
   "sceneName":"startScene",
   "blockList":[  
      {  
         "blockId":1,
         "nextBlockId":2,
         "actionList":[  
            {  
               "actionId":1,
               "type":"CHARACTER"
            },
            {  
               "actionId":2,
               "type":"BACKGROUND"
            },
            {  
               "actionId":3,
               "type":"CHARACTER"
            }
         ]
      },
      {  
         "blockId":2,
         "nextBlockId":3,
         "actionList":[  
            {  
               "actionId":4,
               "type":"TEXT"
            }
         ]
      },
      {  
         "blockId":3,
         "nextBlockId":4,
         "actionList":[  
            {  
               "actionId":5,
               "type":"TEXT"
            }
         ]
      },
      {  
         "blockId":4,
         "nextBlockId":5,
         "actionList":[  
            {  
               "actionId":6,
               "type":"TEXT"
            }
         ]
      },
      {  
         "blockId":5,
         "nextBlockId":6,
         "actionList":[  
            {  
               "actionId":7,
               "type":"CHARACTER"
            }
         ]
      }
   ]
}
```

##/project 
#####GET
projectId=?

Response Data : JSON

example)
```
{
    projectName : "철수 바보",
    projectId : 1,
    sceneList : [
        {
            sceneId : 1,
            nextSceneId : 0,
            sceneName : "START SCENE"
        },
        {
            sceneId : 2,
            nextSceneId : 0,
            sceneName : "SECOND SCENE"
        }
    ]
}
```
######POST 
데이터 형식 : "projectData" : JSON 

example)
```
{
    "projectName" : "New Project",
    "projectId" : 1
}
```
