If you recreate entities you'll have some problems to compile or run code, so here is a tutorial that will explain you how to recreate entities successfully.

Step 1: Erase entities

Step 2: Create entities selecting "list" for foreing keys, and "lazy" for load foreign keys.

Step 3: Replace Persona, Persona_Sucursal and Mov_Persona entities for corresponding file in wiki.




Make Personas and Personas_Sucursal extends AbstractEntity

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

step 7: Replate below code in MovPersonas entity:

This:

    @JoinColumn(name = "Id_Persona", referencedColumnName = "Id_Persona")
    @ManyToOne(optional = false, fetch = FetchType.LAZY)
    private PersonasSucursal idPersona;

    @JoinColumn(name = "Sucursal", referencedColumnName = "Sucursal")
    @ManyToOne(optional = false, fetch = FetchType.LAZY)
    private PersonasSucursal sucursal;

With:

    @JoinColumns({
        @JoinColumn(name = "Id_Persona", referencedColumnName = "Id_Persona"),
        @JoinColumn(name = "Sucursal", referencedColumnName = "Sucursal")})
    @ManyToOne(optional = false, fetch = FetchType.LAZY)
    private PersonasSucursal personasSucursal;

Step 8: Fix problems in MovPersona entity and add getter and setter for personasSucursal attribute in MovPersonas entity.

Step 9: replace code in PersonaSucursal entity and fix problems that appears:

this:

    @OneToMany(cascade = CascadeType.ALL, mappedBy = "idPersona", fetch = FetchType.LAZY)
    private List<MovPersonas> movPersonasList;

    @OneToMany(cascade = CascadeType.ALL, mappedBy = "sucursal", fetch = FetchType.LAZY)
    private List<MovPersonas> movPersonasList1;

with:

    @OneToMany(cascade = CascadeType.ALL, mappedBy = "personasSucursal", fetch = FetchType.LAZY)
    private List<MovPersonas> movPersonasList;
    