```python
def remove(self, mol):
    """Remove matching molecular fragments from a molecule.

    Args:
        mol: The molecule to remove fragments from.

    Returns:
        The molecule with matching fragments removed, optionally preserving the
        last remaining fragment if leave_last is enabled.
    """
    log.debug('Running FragmentRemover')
    for frag in self.fragments:
        if mol.GetNumAtoms() == 0 or (self.leave_last and len(Chem.GetMolFrags(mol)) <= 1):
            break
        removed = Chem.DeleteSubstructs(mol, frag.smarts, onlyFrags=True)
        if not mol.GetNumAtoms() == removed.GetNumAtoms():
            log.info('Removed fragment: %s', frag.name)
        if self.leave_last and removed.GetNumAtoms() == 0:
            break
        mol = removed
    return mol
```
