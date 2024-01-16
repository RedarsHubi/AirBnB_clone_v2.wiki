Welcome to the AirBnB_clone_v2 wiki!


1. To be fixed:

**in models/base_model.py**

`id = Column(String(60), unique=True, nullable=False, primary_key=True)`
`created_at = Column(DateTime, nullable=False, default=(datetime.utcnow()))`
`updated_at = Column(DateTime, nullable=False, default=(datetime.utcnow()))`

In SQLAlchemy, the default parameter is used to provide a default value for a column when no value is explicitly set during object creation. In your case, when you create a new instance of BaseModel, SQLAlchemy should automatically handle the default values for created_at and updated_at.
Therefore, you can simplify your __init__ method by removing the redundant assignments for these attributes. 

2. db Storage
3. file Storage