If you recreate entities you'll have some problems to compile or run code, so here is a tutorial that will explain you how to recreate entities successfully.

Step 1: Erase entities

Step 2: Create entities selecting "list" for foreing keys, and "lazy" for load foreign keys.

Step 3: Make Persona Cli and Persona Sucursal extends AbstractEntity

Step 4: Add below methods in PersonasCli entity:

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
    public Long getPrimaryKey() {
        return Long.valueOf(idPersona);
    }

    @Override
    public void setPrimaryKey(Long primaryKey) {
        idPersona = String.valueOf(primaryKey);
    }

    @Override
    public void setUsuario(PersonasCli user) {
        usuario = user.getIdPersona();
    }

Step 5: Add below methods in Persona Sucursal entity:

    public boolean isLocked(){
        if(Objects.equals(estado.getIdEstado(), Constants.STATUS_BLOCKED)){
            return true;
        }
        return false;
    }

    @Override
    public Long getPrimaryKey() {
        //Nothing to do here
        return null;
    }

    @Override
    public void setPrimaryKey(Long primaryKey) {
        //Nothing to do here
    }

Step 6: Add @NotNull to Foreing keys listed below:

PersonaCli:

           Estado

PersonaSucursal:

           Estado

Step 7: Add @Override annotation to listed methods:

PersonaCli:

           setFecha

PersonaSucursal:

           setFecha
           setUsuario
