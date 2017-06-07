If you recreate entities you'll have some problems to compile or run code, so here is a tutorial that will explain you how to recreate entities successfully.

Step 1: Erase entities, except AbstractEntity

Step 2: Create entities selecting "list" for foreing keys, and "lazy" for load foreign keys.

Step 3: Edit Theme entity:

    Edit toString method lo look like this:
        
    @Override
    public String toString() {
        return name;
    }

Step 4: Edit Persona entity:

    Add @NotNull notation to Estado paped attribute.


    Make persona entity extend from AbstractEntity

    Then add below code:


    public String getSexoString() {
        if (sexo == null) {
            return "-";
        }
        if (sexo) {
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

    @Override
    public void setStatus(Integer STATUS_INACTIVE) {
        estado = new Estados(STATUS_INACTIVE);
    }

Step 5: make PersonaSucursal extends from AbstractEntity

    Then, add below code:

    public boolean isLocked() {
        if (Objects.equals(estado.getIdEstado(), Constants.STATUS_BLOCKED)) {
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

    @Override
    public void setStatus(Integer STATUS_INACTIVE) {
        estado = new Estados(STATUS_INACTIVE);
    }

Step 6: Replace code in MovPersona entity:

    This: 
    
    @JoinColumn(name = "Id_Persona", referencedColumnName = "Id_Persona")
    @ManyToOne(optional = false, fetch = FetchType.LAZY)
    private PersonasSucursal idPersona;
    @JoinColumn(name = "Sucursal", referencedColumnName = "Sucursal")
    @ManyToOne(optional = false, fetch = FetchType.LAZY)
    private PersonasSucursal sucursal;

    Or the PersonasSucursal reference code.

    for:

    @JoinColumns({
        @JoinColumn(name = "Id_Persona", referencedColumnName = "Id_Persona"),
        @JoinColumn(name = "Sucursal", referencedColumnName = "Sucursal")})
    @ManyToOne(optional = false, fetch = FetchType.LAZY)
    private PersonasSucursal personasSucursal;

    Then fix problems, and add getter and setter for personasSucursal atribute.
