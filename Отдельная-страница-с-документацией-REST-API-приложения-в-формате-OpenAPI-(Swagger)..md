{
  "openapi": "3.0.1",
  "servers": [
    {
      "url": "http://localhost:8080",
      "description": "Generated server url"
    }
  ],
  "paths": {
    "/management/clear-caches": {
      "post": {
        "tags": [
          "management-controller"
        ],
        "operationId": "clearCache",
        "responses": {
          "200": {
            "description": "OK",
            "content": {
              "*/*": {
                "schema": {
                  "type": "string"
                }
              }
            }
          }
        }
      }
    },
    "/dynamic_recommendations": {
      "get": {
        "tags": [
          "dynamic-recommendations-controller"
        ],
        "operationId": "getALLDynamicRecommendation",
        "responses": {
          "200": {
            "description": "OK",
            "content": {
              "*/*": {
                "schema": {
                  "type": "array",
                  "items": {
                    "$ref": "#/components/schemas/DynamicRecommendation"
                  }
                }
              }
            }
          }
        }
      },
      "post": {
        "tags": [
          "dynamic-recommendations-controller"
        ],
        "operationId": "createDynamicRecommendation",
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "$ref": "#/components/schemas/DynamicRecommendation"
              }
            }
          },
          "required": true
        },
        "responses": {
          "200": {
            "description": "OK",
            "content": {
              "*/*": {
                "schema": {
                  "$ref": "#/components/schemas/DynamicRecommendation"
                }
              }
            }
          }
        }
      }
    },
    "/rule/stats": {
      "get": {
        "tags": [
          "statistics-rule-controller"
        ],
        "operationId": "getAllStatisticsRule",
        "responses": {
          "200": {
            "description": "OK",
            "content": {
              "*/*": {
                "schema": {
                  "$ref": "#/components/schemas/Stats"
                }
              }
            }
          }
        }
      }
    },
    "/recommendation/{user_id}": {
      "get": {
        "tags": [
          "recommendations-controller"
        ],
        "operationId": "getRecommendation",
        "parameters": [
          {
            "name": "user_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "content": {
              "*/*": {
                "schema": {
                  "$ref": "#/components/schemas/RecommendationResponse"
                }
              }
            }
          }
        }
      }
    },
    "/management/info": {
      "get": {
        "tags": [
          "management-controller"
        ],
        "operationId": "getInfo",
        "responses": {
          "200": {
            "description": "OK",
            "content": {
              "*/*": {
                "schema": {
                  "type": "string"
                }
              }
            }
          }
        }
      }
    },
    "/dynamic_recommendations/{id}": {
      "delete": {
        "tags": [
          "dynamic-recommendations-controller"
        ],
        "operationId": "deleteDynamicRecommendation",
        "parameters": [
          {
            "name": "id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "integer",
              "format": "int64"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "content": {
              "*/*": {
                "schema": {
                  "type": "string"
                }
              }
            }
          }
        }
      }
    }
  },
  "components": {
    "schemas": {
      "DynamicRecommendation": {
        "type": "object",
        "properties": {
          "id": {
            "type": "integer",
            "format": "int64"
          },
          "productName": {
            "type": "string"
          },
          "productId": {
            "type": "string",
            "format": "uuid"
          },
          "productText": {
            "type": "string"
          },
          "dynamicRule": {
            "type": "array",
            "items": {
              "$ref": "#/components/schemas/DynamicRule"
            }
          }
        }
      },
      "DynamicRule": {
        "type": "object",
        "properties": {
          "id": {
            "type": "integer",
            "format": "int64"
          },
          "query": {
            "type": "string"
          },
          "arguments": {
            "type": "array",
            "items": {
              "type": "string"
            }
          },
          "negate": {
            "type": "boolean"
          },
          "dynamicRecommendation": {
            "$ref": "#/components/schemas/DynamicRecommendation"
          },
          "statisticsRule": {
            "$ref": "#/components/schemas/StatisticsRule"
          }
        }
      },
      "StatisticsRule": {
        "type": "object",
        "properties": {
          "id": {
            "type": "integer",
            "format": "int64"
          },
          "count": {
            "type": "integer",
            "format": "int64"
          },
          "dynamicRule": {
            "$ref": "#/components/schemas/DynamicRule"
          }
        }
      },
      "Stats": {
        "type": "object",
        "properties": {
          "stats": {
            "type": "array",
            "items": {
              "$ref": "#/components/schemas/StatisticsRule"
            }
          }
        }
      },
      "Recommendation": {
        "type": "object",
        "properties": {
          "name": {
            "type": "string"
          },
          "id": {
            "type": "string",
            "format": "uuid"
          },
          "text": {
            "type": "string"
          }
        }
      },
      "RecommendationResponse": {
        "type": "object",
        "properties": {
          "user_id": {
            "type": "string",
            "format": "uuid"
          },
          "recommendations": {
            "type": "array",
            "items": {
              "$ref": "#/components/schemas/Recommendation"
            }
          }
        }
      }
    }
  }
}
