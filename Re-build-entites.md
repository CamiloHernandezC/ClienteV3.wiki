If you recreate entities you'll have some problems to compile or run code, so here is a tutorial that will explain you how to recreate entities successfully.

Step 1: Erase entities

Step 2: Create entities selecting "list" for foreing keys, and "lazy" for load foreign keys.

Step 3: Make Personas and Personas_Sucursal extends AbstractEntity

Step 4: Add below methods in Personas entity:

    public String getSexoString() {
        if(sexo==null){
            return "-";
        }
        if(sexo){
            return "M";
        }
        return "F";
    }

    @Override
    public int getPrimaryKey() {
        return idPersona;
    }

    @Override
    public void setPrimaryKey(int primaryKey) {
        idPersona = primaryKey;
    }

    @Override
    public void setUser(Personas user) {
        usuario = user.getIdPersona();
    }
    
    @Override
    public void setDate(Date date) {
        fecha = date;
    }

Step 5: Add below methods in PersonasSucursal entity:

    public boolean isLocked(){
        if(Objects.equals(estado.getIdEstado(), Constants.STATUS_BLOCKED)){
            return true;
        }
        return false;
    }

    @Override
    public int getPrimaryKey() {
        //Nothing to do here
        return 0;
    }

    @Override
    public void setPrimaryKey(int primaryKey) {
        //Nothing to do here
    }

    @Override
    public void setUser(Personas user) {
        usuario = user;
    }

    @Override
    public void setDate(Date date) {
        fecha = date;
    }

Step 6: Add @NotNull to Foreing keys listed below:

Persona:

           Estado

PersonaSucursal:

           Estado
