graph TB
    subgraph "View Layer (PyQt6 UI)"
        MainWindow["MainWindow<br/>QMainWindow"]
        BoardTab["BoardTab<br/>QWidget"]
        FeedTab["FeedTab<br/>QWidget"]
        StatsTab["StatsTab<br/>QWidget"]
        ArchiveTab["ArchiveTab<br/>QWidget"]
        
        TaskDialog["TaskDialog<br/>QDialog"]
        SectionDialog["SectionDialog<br/>QDialog"]
        ColumnsDialog["ColumnsDialog<br/>QDialog"]
        TaskViewDialog["TaskViewDialog<br/>QDialog"]
        
        TaskCard["TaskCard<br/>QFrame"]
        SectionCard["SectionCard<br/>QFrame"]
        KanbanBoardZone["KanbanBoardZone<br/>QWidget"]
        SectionsZone["SectionsZone<br/>QWidget"]
    end
    
    subgraph "ViewModel Layer (Business Logic)"
        BaseVM["BaseViewModel<br/>QObject"]
        TaskVM["TaskViewModel"]
        SectionVM["SectionViewModel"]
        BoardVM["BoardViewModel"]
        FeedVM["FeedViewModel"]
        StatsVM["StatsViewModel"]
        ArchiveVM["ArchiveViewModel"]
        NotificationVM["NotificationViewModel"]
        SettingsVM["SettingsViewModel"]
    end
    
    subgraph "Model Layer (Data Access)"
        Entities["Entities<br/>Task, Section, Tag,<br/>Attachment, TimeLog,<br/>BoardColumn"]
        
        TaskRepo["TaskRepo"]
        SectionRepo["SectionRepo"]
        TagRepo["TagRepo"]
        AttachmentRepo["AttachmentRepo"]
        TimeLogRepo["TimeLogRepo"]
        ColumnRepo["ColumnRepo"]
        ArchiveRepo["ArchiveRepo"]
        StatsRepo["StatsRepo"]
        NotificationRepo["NotificationRepo"]
        SettingsRepo["SettingsRepo"]
    end
    
    subgraph "Database Layer"
        SQLite["SQLite<br/>tasks.db"]
        Connection["Connection Manager<br/>WAL, Transactions"]
        Migrations["Migrations<br/>schema.sql"]
    end
    
    subgraph "External Components"
        Matplotlib["matplotlib<br/>Графики"]
        QSystemTray["QSystemTrayIcon<br/>Уведомления"]
        FileSystem["File System<br/>storage/, backups/"]
    end
    
    %% View ↔ ViewModel связи
    MainWindow -->|"signals/slots"| TaskVM
    MainWindow -->|"signals/slots"| SectionVM
    MainWindow -->|"signals/slots"| BoardVM
    MainWindow -->|"signals/slots"| FeedVM
    MainWindow -->|"signals/slots"| StatsVM
    MainWindow -->|"signals/slots"| ArchiveVM
    MainWindow -->|"signals/slots"| NotificationVM
    MainWindow -->|"signals/slots"| SettingsVM
    
    BoardTab -->|"vm: BoardViewModel"| BoardVM
    FeedTab -->|"vm: FeedViewModel"| FeedVM
    StatsTab -->|"vm: StatsViewModel"| StatsVM
    ArchiveTab -->|"vm: ArchiveViewModel"| ArchiveVM
    
    TaskDialog -->|"vm: TaskViewModel"| TaskVM
    SectionDialog -->|"vm: SectionViewModel"| SectionVM
    
    TaskCard -->|"refresh_views()"| BoardVM
    SectionCard -->|"refresh_parent_board()"| BoardVM
    
    %% ViewModel ↔ Model связи
    TaskVM -->|"CRUD operations"| TaskRepo
    SectionVM -->|"CRUD operations"| SectionRepo
    BoardVM -->|"get_board_data()"| TaskRepo
    BoardVM -->|"get_board_data()"| SectionRepo
    BoardVM -->|"move_task()"| ColumnRepo
    FeedVM -->|"get_filtered_tasks()"| TaskRepo
    StatsVM -->|"get_stats_data()"| StatsRepo
    ArchiveVM -->|"restore_task()"| ArchiveRepo
    NotificationVM -->|"check_deadlines()"| NotificationRepo
    SettingsVM -->|"get/set theme"| SettingsRepo
    
    TaskRepo -->|"add_attachment()"| AttachmentRepo
    TaskRepo -->|"process_column_change()"| TimeLogRepo
    
    %% Model ↔ Database связи
    TaskRepo -->|"SQL queries"| Connection
    SectionRepo -->|"SQL queries"| Connection
    TagRepo -->|"SQL queries"| Connection
    AttachmentRepo -->|"SQL queries"| Connection
    TimeLogRepo -->|"SQL queries"| Connection
    ColumnRepo -->|"SQL queries"| Connection
    ArchiveRepo -->|"SQL queries"| Connection
    StatsRepo -->|"SQL queries"| Connection
    NotificationRepo -->|"SQL queries"| Connection
    SettingsRepo -->|"SQL queries"| Connection
    
    Connection -->|"read/write"| SQLite
    Migrations -->|"init schema"| SQLite
    
    %% View ↔ External связи
    StatsTab -->|"build charts"| Matplotlib
    MainWindow -->|"show notifications"| QSystemTray
    AttachmentRepo -->|"copy/delete files"| FileSystem
    MainWindow -->|"backup/restore DB"| FileSystem
    
    %% Наследование
    BaseVM <|-- TaskVM
    BaseVM <|-- SectionVM
    BaseVM <|-- BoardVM
    BaseVM <|-- FeedVM
    BaseVM <|-- StatsVM
    BaseVM <|-- ArchiveVM
    BaseVM <|-- NotificationVM
    BaseVM <|-- SettingsVM
    
    %% Стилизация
    classDef view fill:#FFE4B5,stroke:#333,stroke-width:2px
    classDef viewmodel fill:#B0E0E6,stroke:#333,stroke-width:2px
    classDef model fill:#98FB98,stroke:#333,stroke-width:2px
    classDef database fill:#DDA0DD,stroke:#333,stroke-width:2px
    classDef external fill:#F0E68C,stroke:#333,stroke-width:2px
    
    class MainWindow,BoardTab,FeedTab,StatsTab,ArchiveTab,TaskDialog,SectionDialog,ColumnsDialog,TaskViewDialog,TaskCard,SectionCard,KanbanBoardZone,SectionsZone view
    class BaseVM,TaskVM,SectionVM,BoardVM,FeedVM,StatsVM,ArchiveVM,NotificationVM,SettingsVM viewmodel
    class Entities,TaskRepo,SectionRepo,TagRepo,AttachmentRepo,TimeLogRepo,ColumnRepo,ArchiveRepo,StatsRepo,NotificationRepo,SettingsRepo model
    class SQLite,Connection,Migrations database
    class Matplotlib,QSystemTray,FileSystem external