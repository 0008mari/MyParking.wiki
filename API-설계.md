<br/>

# API with Swagger UI 
![Spring Boot + Swagger 3 (OpenAPI 3)](https://postfiles.pstatic.net/MjAyMjA0MThfNzcg/MDAxNjUwMjQ0NDMzMjA3.pnRqu9sjHTo-hoEPEivEP6mdPyZ_pboj_3sTXb8b7qcg.N_9-TO1Jd7u13bA3PO4Gi42Sp9tKGrJHtpTzsbQChJog.PNG.skyblue5023/myparkingSwagger3.png?type=w966)



# API Documentation 
```json
// 20220418100944
// http://localhost:8080/v3/api-docs

{
  "openapi": "3.0.3",
  "info": {
    "title": "myparking API",
    "description": "주차장 안내 서비스",
    "version": "1.0"
  },
  "servers": [
    {
      "url": "http://localhost:8080",
      "description": "Inferred Url"
    }
  ],
  "tags": [
    {
      "name": "parking-api-controller",
      "description": "Parking Api Controller"
    },
    {
      "name": "review-api-controller",
      "description": "Review Api Controller"
    }
  ],
  "paths": {
    "/api/v1/parkings": {
      "get": {
        "tags": [
          "parking-api-controller"
        ],
        "summary": "모든 주차장 목록 출력",
        "operationId": "showAllParkingUsingGET",
        "responses": {
          "200": {
            "description": "OK !!",
            "content": {
              "*/*": {
                "schema": {
                  "type": "array",
                  "items": {
                    "$ref": "#/components/schemas/ParkingListResponseDto"
                  }
                }
              }
            }
          },
          "400": {
            "description": "BAD REQUEST !!"
          },
          "404": {
            "description": "NOT FOUND !!"
          },
          "500": {
            "description": "INTERNAL SERVER ERROR !!"
          }
        }
      }
    },
    "/api/v1/reviews": {
      "get": {
        "tags": [
          "review-api-controller"
        ],
        "summary": "모든 리뷰 출력",
        "operationId": "findAllUsingGET",
        "responses": {
          "200": {
            "description": "OK !!",
            "content": {
              "*/*": {
                "schema": {
                  "type": "array",
                  "items": {
                    "$ref": "#/components/schemas/ReviewsListResponseDto"
                  }
                }
              }
            }
          },
          "400": {
            "description": "BAD REQUEST !!"
          },
          "404": {
            "description": "NOT FOUND !!"
          },
          "500": {
            "description": "INTERNAL SERVER ERROR !!"
          }
        }
      },
      "post": {
        "tags": [
          "review-api-controller"
        ],
        "summary": "리뷰 등록",
        "operationId": "saveUsingPOST",
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "$ref": "#/components/schemas/ReviewsSaveRequestDto"
              }
            }
          }
        },
        "responses": {
          "200": {
            "description": "OK !!",
            "content": {
              "*/*": {
                "schema": {
                  "type": "integer",
                  "format": "int64"
                }
              }
            }
          },
          "400": {
            "description": "BAD REQUEST !!"
          },
          "404": {
            "description": "NOT FOUND !!"
          },
          "500": {
            "description": "INTERNAL SERVER ERROR !!"
          }
        }
      }
    },
    "/api/v1/reviews/{id}": {
      "get": {
        "tags": [
          "review-api-controller"
        ],
        "summary": "id값을 가지는 리뷰의 정보 출력",
        "operationId": "findByIdUsingGET",
        "parameters": [
          {
            "name": "id",
            "in": "path",
            "description": "id",
            "required": true,
            "style": "simple",
            "schema": {
              "type": "integer",
              "format": "int64"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "OK !!",
            "content": {
              "*/*": {
                "schema": {
                  "$ref": "#/components/schemas/ReviewsResponseDto"
                }
              }
            }
          },
          "400": {
            "description": "BAD REQUEST !!"
          },
          "404": {
            "description": "NOT FOUND !!"
          },
          "500": {
            "description": "INTERNAL SERVER ERROR !!"
          }
        }
      },
      "put": {
        "tags": [
          "review-api-controller"
        ],
        "summary": "리뷰 수정",
        "operationId": "updateUsingPUT",
        "parameters": [
          {
            "name": "id",
            "in": "path",
            "description": "id",
            "required": true,
            "style": "simple",
            "schema": {
              "type": "integer",
              "format": "int64"
            }
          }
        ],
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "$ref": "#/components/schemas/ReviewsUpdateRequestDto"
              }
            }
          }
        },
        "responses": {
          "200": {
            "description": "OK !!",
            "content": {
              "*/*": {
                "schema": {
                  "type": "integer",
                  "format": "int64"
                }
              }
            }
          },
          "400": {
            "description": "BAD REQUEST !!"
          },
          "404": {
            "description": "NOT FOUND !!"
          },
          "500": {
            "description": "INTERNAL SERVER ERROR !!"
          }
        }
      },
      "delete": {
        "tags": [
          "review-api-controller"
        ],
        "summary": "리뷰 삭제",
        "operationId": "deleteUsingDELETE",
        "parameters": [
          {
            "name": "id",
            "in": "path",
            "description": "id",
            "required": true,
            "style": "simple",
            "schema": {
              "type": "integer",
              "format": "int64"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "OK !!",
            "content": {
              "*/*": {
                "schema": {
                  "type": "integer",
                  "format": "int64"
                }
              }
            }
          },
          "400": {
            "description": "BAD REQUEST !!"
          },
          "404": {
            "description": "NOT FOUND !!"
          },
          "500": {
            "description": "INTERNAL SERVER ERROR !!"
          }
        }
      }
    }
  },
  "components": {
    "schemas": {
      "ParkingListResponseDto": {
        "title": "ParkingListResponseDto",
        "type": "object",
        "properties": {
          "address": {
            "type": "string"
          },
          "fee": {
            "type": "integer",
            "format": "int32"
          },
          "name": {
            "type": "string"
          },
          "phone": {
            "type": "string"
          }
        }
      },
      "ReviewsListResponseDto": {
        "title": "ReviewsListResponseDto",
        "type": "object",
        "properties": {
          "content": {
            "type": "string"
          },
          "id": {
            "type": "integer",
            "format": "int64"
          },
          "modifiedDate": {
            "type": "string",
            "format": "date-time"
          },
          "title": {
            "type": "string"
          }
        }
      },
      "ReviewsResponseDto": {
        "title": "ReviewsResponseDto",
        "type": "object"
      },
      "ReviewsSaveRequestDto": {
        "title": "ReviewsSaveRequestDto",
        "type": "object",
        "properties": {
          "author": {
            "type": "string"
          },
          "content": {
            "type": "string"
          },
          "title": {
            "type": "string"
          }
        }
      },
      "ReviewsUpdateRequestDto": {
        "title": "ReviewsUpdateRequestDto",
        "type": "object",
        "properties": {
          "content": {
            "type": "string"
          },
          "title": {
            "type": "string"
          }
        }
      }
    }
  }
}
```

