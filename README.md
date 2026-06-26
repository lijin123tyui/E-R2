erDiagram
    SYS_USER {
        bigint id PK
        varchar username
        varchar password
        varchar nickname
        varchar email
        varchar avatar
        datetime create_time
        datetime update_time
    }

    MODEL_3D {
        bigint id PK
        varchar model_name
        varchar file_path
        varchar cover_img
        text `desc`
        bigint category FK
        int download_num
        datetime upload_time
        bigint user_id FK
    }

    CATEGORY {
        bigint id PK
        varchar cate_name
        varchar cate_desc
    }

    DOWNLOAD_RECORD {
        bigint id PK
        bigint user_id FK
        bigint model_id FK
        datetime download_time
    }

    COMMENT {
        bigint id PK
        bigint user_id FK
        bigint model_id FK
        text content
        datetime create_time
    }

    %% 关系定义
    SYS_USER ||--o{ MODEL_3D : "上传"
    CATEGORY ||--o{ MODEL_3D : "归类"
    SYS_USER ||--o{ DOWNLOAD_RECORD : "下载"
    MODEL_3D ||--o{ DOWNLOAD_RECORD : "被下载"
    SYS_USER ||--o{ COMMENT : "发布评论"
    MODEL_3D ||--o{ COMMENT : "接收评论"
