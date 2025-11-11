# TinyFeed

シンプルな SNS / フィード型 Web アプリケーション  
ユーザーはログインし、テキスト投稿・閲覧ができるミニマルな SNS を実現します

## 使用技術

| 分類 | 技術 |
|---|---|
| フロントエンド | Next.js (App Router), React, shadcn/ui |
| フォームバリデーション | React Hook Form + Zod |
| スタイリング | Tailwind CSS |
| 認証 | NextAuth または DB 認証 |
| バックエンド API | Next.js Route Handlers または Hono |
| ORM / DB | Prisma + (SQLite / PostgreSQL / PlanetScale等) |

##  機能概要

- ユーザー登録 / ログイン
- 投稿作成（テキスト）
- 投稿一覧（フィード表示）
- 自分の投稿の削除
- プロフィール（後から拡張可能）

## Prisma スキーマ（例）

```prisma
model User {
  id        String   @id @default(cuid())
  name      String?
  email     String   @unique
  image     String?
  posts     Post[]
  createdAt DateTime @default(now())
}

model Post {
  id        String   @id @default(cuid())
  content   String
  author    User     @relation(fields: [authorId], references: [id])
  authorId  String
  createdAt DateTime @default(now())
}
```

