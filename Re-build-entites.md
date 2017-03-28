If you recreate entities you'll have some problems to compile or run code, so here is a tutorial that will explain you how to recreate entities successfully.

Step 1: Erase entities

Step 2: Create entities selecting "list" for foreing keys, and "lazy" for load foreign keys.

Step 3: Add getsexoString method in PersonasCli entity:

public String getSexoString() {
        if(sexo==null){
            return "-";
        }
        if(sexo){
            return "M";
        }
        return "F";
    }

Step 4: Add @NotNull to Foreing keys listed below:

PersonaCli:

           Estado

PersonaSucursal:

           Estado

Step 5: Add isLocked method in persona sucursal entity:

    public boolean isLocked(){
        if(Objects.equals(estado.getIdEstado(), Constants.STATUS_BLOCKED)){
            return true;
        }
        return false;
    }

