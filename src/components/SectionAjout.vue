<template>
     <section class="container w-50 bg-white shadow p-5 mt-5 ">
        <h5 class="fw-bold">Ajouter un nouvel étudiant</h5>
        <form class="p-4 shadow bg-white rounded mt-5">
            <div class="mb-3">
                <label class="form-label">Nom</label>
                <input class="form-control" type="text" placeholder="Nom de l'étudiant" required>
            </div>
            
            <div class="mb-3">
                <label class="form-label">Prénoms</label>
                <input  class="form-control" type="text" placeholder="Prénoms de l'étudiant" required>
            </div>
            
            <div class="mb-3">
                <label class="form-label">Note sur 20</label>
                <input class="form-control"  type="number" placeholder="Note physique (0-20)" required><br>
                <input class="form-control" type="number" placeholder="Note mathematiques(0-20)" required>
            </div>
            
            <div class="mb-3 d-flex align-items-center gap-3">
                <input class="btn btn-primary w-75" type="submit" value="Ajouter">
                <input class="btn btn-danger w-25" type="reset" value="Annuler">
            </div>
           
        </form>
    </section>
</template>