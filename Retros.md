Đây là tài liệu ghi lại kiến thức lúc làm, đọc.

# Overview
## First step
### Setup
```bash
$ npm i -g @nestjs/cli
$ nest new project-name
$ npm run start
```
#### ✏ Flatform
There are two HTTP platforms supported out-of-the-box: **express** and **fastify**:

`Express` is a well-known minimalist web framework for node. It's a battle tested, production-ready library with **lots of resources** implemented by the community. The @nestjs/platform-express package is used by default. Many users are well served with Express, and need take no action to enable it.

`Fastify` is a **high performance and low overhead framework** highly focused on providing maximum efficiency and speed

## Controllers
A controller's purpose is to **receive specific requests** for the application, has **more than one route**, and different routes can perform different actions

??? **decorators**
> To create a controller using the CLI, simply execute the `$ nest g controller cats` command.

Nest employs two different options for responses:
- Standard (recommended): returns a JavaScript object or array, it will automatically be serialized to JSON; returns a JavaScript primitive type (e.g., string, number, boolean), Nest will send just the value without attempting to serialize it. The response's status code is **always 200(GET), 201(POST) by default**. Using `@HttpCode(...)`
- Library-specific: use the library-specific (e.g., Express) response object, which can be injected using the `@Res()` (e.g.`findAll(@Res() response)`)
> Hot-reload: https://docs.nestjs.com/recipes/hot-reload

### Use Express response
#### ✏ Note
```js
import { Controller, Get, Post, Res, HttpStatus } from '@nestjs/common';
import { Response } from 'express';
```

## Providers (Services)
This service will be responsible for **data storage and retrieval**, and is designed to be used by the `CatsController`

```ts
// cats.service.ts

import { Injectable } from '@nestjs/common';
import { Cat } from './interfaces/cat.interface';

@Injectable()
export class CatsService {
// ??? này chi ta
// và Cat[] = [] là ý gì???
  private readonly cats: Cat[] = [];

  create(cat: Cat) {
    this.cats.push(cat);
  }

  findAll(): Cat[] {
    return this.cats;
  }
}
```
??? typeorm doesn't working in hot reload (webpack)
??? table user nên là UserModule hay AuthModule


> Lời dặn:
> Authen gom có login, logout, register, forgot pass, verify register, ...
> User là CRUD cho user service




